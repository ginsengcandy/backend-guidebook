# 로깅 설정

## 학습 목표

Spring Boot의 로깅 초기화 순서, Logback 기본값, 로그 레벨 계층, appender, profile별 로그 설정을 이해한다. 운영 서버에서 `DEBUG` 남발, 개인정보 로그, 동기 파일 appender, JSON 로그 구조 부재가 장애 분석과 비용에 어떤 영향을 주는지 판단할 수 있어야 한다.

## 핵심 개념

Spring Boot는 기본적으로 Commons Logging API를 내부 로깅에 사용하고, starter 환경에서는 Logback을 기본 로깅 구현체로 선택한다. 공식 문서는 콘솔 로그, 파일 로그, 로그 레벨, 로그 그룹, Logback 확장 설정을 `logging.*` 프로퍼티와 `logback-spring.xml`로 제어할 수 있다고 설명한다. 이 유닛은 그 내용을 반영해 로깅을 `System.out.println`의 대체가 아니라 설정 단계부터 운영 표준을 적용하는 계층으로 다룬다.

로그 레벨은 `TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR` 순서로 심각도를 표현한다. logger name은 보통 패키지 이름과 맞물려 계층 구조를 이루며, `com.example.order`에 `DEBUG`를 주면 하위 패키지 logger가 상속받는다. 운영에서는 root를 `INFO` 또는 `WARN`으로 두고, 장애 분석이 필요한 특정 패키지만 임시로 낮춘다.

Appender는 로그 이벤트의 목적지다. 콘솔 appender는 컨테이너 표준 출력으로 보내고, file appender는 디스크 파일에 기록하며, rolling policy는 크기나 날짜 기준으로 파일을 회전한다. Encoder와 layout은 한 줄의 형식을 정한다. ELK, Loki, Cloud Logging 같은 수집기가 있다면 JSON encoder로 `timestamp`, `level`, `logger`, `traceId`, `spanId`, `message` 필드를 안정적으로 내보내는 편이 검색에 유리하다.

MDC(Mapped Diagnostic Context)는 요청 단위의 추적 정보를 로그에 넣는 장치다. 필터나 interceptor에서 `traceId`, `userId`를 MDC에 넣으면 같은 스레드에서 발생한 로그가 동일한 문맥을 공유한다. 단, 스레드 풀과 비동기 실행에서는 MDC 전파와 제거가 중요하다. 제거하지 않으면 다음 요청 로그에 이전 요청의 식별자가 섞인다.

## 동작 원리

Spring Boot는 애플리케이션 컨텍스트가 완전히 뜨기 전 매우 이른 시점에 로깅 시스템을 초기화한다. 그래서 `@PropertySource`로 늦게 읽히는 값은 초기 로깅 설정에 쓰기 어렵고, `application.yml`, 환경변수, 시스템 프로퍼티처럼 부트스트랩 단계에서 읽히는 설정을 써야 한다. `logback.xml`보다 `logback-spring.xml`을 쓰면 Spring Boot의 profile 확장과 property 확장을 사용할 수 있다.

로그 이벤트가 발생하면 logger는 현재 레벨을 확인한다. 활성 레벨보다 낮은 이벤트는 appender까지 가지 않고 버려진다. 통과한 이벤트는 appender로 전달되고, encoder가 문자열이나 JSON 바이트로 변환한다. 파일 appender라면 rolling policy가 현재 파일 크기나 날짜를 보고 새 파일로 넘길지 결정한다.

Actuator의 `/actuator/loggers`를 노출하면 런타임에 특정 logger level을 바꿀 수 있다. 이 기능은 장애 상황에서 `org.hibernate.SQL`이나 특정 비즈니스 패키지만 잠깐 `DEBUG`로 내릴 때 유용하지만, 엔드포인트를 보호하지 않으면 공격자가 로그 양을 폭증시키거나 내부 동작을 관찰할 수 있다.

## 백엔드 실무 연결

컨테이너 환경에서는 로그 파일을 애플리케이션 컨테이너 내부에 오래 쌓기보다 표준 출력으로 내보내고, 노드/플랫폼의 로그 에이전트가 수집하게 만드는 경우가 많다. Docker 문서는 컨테이너의 표준 출력과 표준 에러를 로깅 드라이버가 수집한다고 설명하므로, Spring Boot 서버는 콘솔 appender와 구조화 로그를 우선 고려한다.

Uber Engineering은 대규모 마이크로서비스 운영에서 로그, 메트릭, trace를 함께 연결해 원인을 좁히는 관측성을 강조한다. 이 관점을 Spring Boot에 적용하면 단순히 에러 메시지를 많이 남기는 것이 아니라, 요청 ID와 trace ID를 모든 애플리케이션 로그에 넣고, 같은 ID로 분산 trace와 메트릭을 따라갈 수 있게 해야 한다.

실무 장애 사례로는 특정 API에서 DB deadlock이 발생했는데 기본 로그에는 “could not execute statement”만 남는 경우가 있다. 이때 `org.hibernate.SQL`과 `org.hibernate.orm.jdbc.bind`를 임시로 DEBUG/TRACE로 켜면 실제 SQL과 바인딩 값을 확인할 수 있지만, 운영에서는 개인정보와 로그량 때문에 짧은 시간만 켜고 되돌려야 한다.

## 예시

```yaml
logging:
  level:
    root: INFO
    com.example.order: DEBUG
    org.hibernate.SQL: WARN
  pattern:
    console: "%d{yyyy-MM-dd'T'HH:mm:ss.SSSXXX} %-5level [%X{traceId:-no-trace}] %logger{36} - %msg%n"
```

```xml
<!-- logback-spring.xml -->
<configuration>
  <springProfile name="prod">
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
      <encoder>
        <pattern>%d %-5level [%X{traceId:-}] %logger{36} - %msg%n</pattern>
      </encoder>
    </appender>
    <root level="INFO">
      <appender-ref ref="CONSOLE"/>
    </root>
  </springProfile>
</configuration>
```

## 흔한 실수

1. 운영 root logger를 DEBUG로 둔다.

```yaml
logging:
  level:
    root: DEBUG
```

Spring, Hibernate, HTTP client 로그가 모두 늘어나 디스크, 수집 비용, 검색 지연이 커진다. 운영에서는 문제 범위를 좁힌 logger만 짧게 DEBUG로 변경한다.

2. 민감정보를 그대로 로그에 남긴다.

```java
log.info("login request email={}, password={}", email, password);
log.info("Authorization={}", request.getHeader("Authorization"));
```

비밀번호, access token, refresh token, 주민등록번호, 카드번호는 로그 수집 시스템과 백업까지 퍼진다. 마스킹하거나 아예 기록하지 않는 정책을 둔다.

3. MDC를 제거하지 않는다.

```java
MDC.put("traceId", traceId);
filterChain.doFilter(request, response);
```

스레드 풀을 재사용하는 서버에서는 다음 요청 로그에 이전 `traceId`가 남을 수 있다. `finally`에서 `MDC.clear()` 또는 해당 key 제거를 수행한다.

4. 로그 메시지 문자열을 미리 조립한다.

```java
log.debug("payload=" + expensiveSerialize(payload));
```

DEBUG가 꺼져 있어도 직렬화 비용이 발생할 수 있다. 파라미터 바인딩이나 레벨 가드를 사용한다.

## 체크 질문

- `logback-spring.xml`이 `logback.xml`보다 Spring Boot에서 유리한 경우는 무엇인가?
- logger level이 appender에 도달하기 전에 어떤 기준으로 필터링되는가?
- 컨테이너 환경에서 콘솔 로그가 파일 로그보다 자주 쓰이는 이유는 무엇인가?
- MDC를 스레드 풀에서 사용할 때 `finally` 정리가 필요한 이유는 무엇인가?

## 요약

Spring Boot 로깅 설정은 로그 레벨, appender, encoder, rolling policy, MDC를 조합해 운영에서 검색 가능한 증거를 남기는 작업이다. 좋은 설정은 필요한 logger만 세밀하게 열고, 민감정보를 배제하며, trace ID와 구조화 필드로 장애 분석 경로를 짧게 만든다.

## 참고 출처

- https://docs.spring.io/spring-boot/reference/features/logging.html : Spring Boot의 기본 Logback 사용, 로그 레벨, 파일 로그, `logback-spring.xml` 확장 내용을 반영했다.
- https://logback.qos.ch/manual/architecture.html : logger, appender, layout/encoder, level 계층 구조를 핵심 개념과 동작 원리에 반영했다.
- https://docs.docker.com/engine/logging/ : 컨테이너 표준 출력 로그와 logging driver 수집 방식을 백엔드 실무 연결에 반영했다.

## 자체 검수

이 유닛은 `Logback`, `logger level`, `appender`, `encoder`, `MDC`, `logback-spring.xml`, `logging.level`처럼 Spring Boot 로깅 설정에 직접 연결된 개념만 다룬다. 예시도 로그 패턴, Hibernate SQL logger, MDC 정리, 민감정보 로깅 금지에 집중되어 다른 Spring Boot 설정 유닛으로 치환하기 어렵다.
