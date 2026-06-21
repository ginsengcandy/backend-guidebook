# application.yml

## 학습 목표

- `application.yml`이 Spring Boot 애플리케이션 설정값을 계층 구조로 표현하는 파일임을 설명할 수 있다.
- property binding, relaxed binding, profile document, list/map 설정을 이해한다.
- 백엔드에서 DB, 서버 포트, 로깅, actuator, 외부 API 설정을 안전하게 관리할 수 있다.

## 핵심 개념

`application.yml`은 Spring Boot의 externalized configuration을 표현하는 대표 파일이다. YAML은 들여쓰기 기반 계층 구조를 사용해 `server.port`, `spring.datasource.url`, `logging.level` 같은 property를 읽기 쉽게 작성한다.

Spring Boot는 여러 property source를 합쳐 Environment를 만든다. `application.yml`은 그중 하나이며, command line argument, 환경 변수, profile-specific file 등이 더 높은 우선순위를 가질 수 있다.

Relaxed binding은 `my.service-url`, `my.serviceUrl`, `MY_SERVICE_URL`처럼 서로 다른 표기법을 같은 property로 묶어주는 기능이다. 환경 변수 기반 배포에서 특히 유용하다.

## 동작 원리

Boot는 시작 시 config data loader를 통해 `application.yml`, `application-{profile}.yml` 등을 읽는다. 활성 profile에 맞는 문서와 기본 문서를 병합하고, 우선순위가 높은 값이 낮은 값을 덮어쓴다.

`@ConfigurationProperties`를 사용하면 여러 설정값을 타입 안전한 객체로 바인딩할 수 있다. 단일 값을 `@Value`로 흩뿌리는 것보다 관련 설정의 구조와 validation을 관리하기 쉽다.

YAML은 들여쓰기가 의미다. tab/space 혼용, 잘못된 indentation, list 구조 오류는 설정이 의도와 다르게 로딩되는 원인이 된다.

## 백엔드 실무 연결

DB URL, connection pool size, Redis host, 외부 API timeout, actuator 노출 범위는 `application.yml`에서 자주 관리한다. 운영값은 환경 변수나 secret manager로 덮어씌우는 구조가 안전하다.

설정값도 API 계약처럼 변경 관리가 필요하다. timeout 기본값을 1초에서 10초로 바꾸면 장애 전파 양상이 달라진다. 설정 변경은 코드 변경만큼 리뷰해야 한다.

민감 정보는 저장소에 commit하지 않는다. `application.yml`에는 placeholder를 두고 실제 값은 환경 변수나 secret 시스템에서 주입한다.

## 예시

```yaml
server:
  port: 8080

spring:
  datasource:
    url: ${DB_URL}
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}

management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics
```

DB secret은 환경 변수로 받고, actuator 노출 endpoint는 필요한 것만 제한한다.

## 흔한 실수

- secret을 그대로 commit한다.
  ```yaml
  spring:
    datasource:
      password: real-prod-password
  ```
- YAML 들여쓰기를 잘못한다.
  ```yaml
  spring:
  datasource:
    url: jdbc:postgresql://...
  ```
- 모든 actuator endpoint를 운영에 노출한다.
  ```yaml
  management.endpoints.web.exposure.include: "*"
  ```

## 체크 질문

1. `application.yml`은 Spring Environment의 유일한 설정 source인가?
2. Relaxed binding이 환경 변수 배포에서 유용한 이유는 무엇인가?
3. `@ConfigurationProperties`가 관련 설정 묶음에 유리한 이유는 무엇인가?
4. 운영 secret을 yml에 직접 넣으면 어떤 위험이 생기는가?

## 요약

`application.yml`은 Spring Boot 설정을 계층적으로 표현하는 파일이다. Boot는 여러 property source와 profile 문서를 병합해 Environment를 구성한다. 백엔드에서는 설정 우선순위, 타입 안전 바인딩, secret 분리, actuator 노출 범위를 신중히 관리해야 한다.

## 참고 출처

- [Spring Boot Reference - Externalized Configuration](https://docs.spring.io/spring-boot/reference/features/external-config.html): property source와 config data loading, 우선순위를 반영했다.
- [Spring Boot Reference - YAML](https://docs.spring.io/spring-boot/reference/features/external-config.html#features.external-config.files.yaml): YAML 설정 파일 사용 방식을 반영했다.
- [Spring Boot Reference - Configuration Properties](https://docs.spring.io/spring-boot/reference/features/external-config.html#features.external-config.typesafe-configuration-properties): 타입 안전 property binding과 relaxed binding을 반영했다.

## 자체 검수

이 유닛은 application.yml, property source, relaxed binding, ConfigurationProperties, profile document, actuator exposure처럼 Boot 설정 파일 전용 개념으로 구성했다. 예시도 DB/actuator 설정이라 외부 설정 관리 유닛보다 yml 파일 구조에 초점을 둔다.
