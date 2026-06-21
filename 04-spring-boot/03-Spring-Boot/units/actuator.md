# Actuator

## 학습 목표

Spring Boot Actuator가 애플리케이션의 내부 상태를 HTTP 또는 JMX 엔드포인트로 노출하는 방식을 이해한다. `/actuator/health`, `/actuator/metrics`, `/actuator/prometheus`, `/actuator/info`, `/actuator/loggers`가 각각 어떤 운영 질문에 답하는지 구분하고, 민감한 엔드포인트를 보안 설정 없이 공개했을 때 생기는 위험을 판단할 수 있어야 한다.

## 핵심 개념

Actuator의 핵심 단위는 엔드포인트(endpoint)다. 엔드포인트는 애플리케이션의 상태, 설정, 메트릭, 로깅 레벨, 스레드 덤프 같은 운영 정보를 조회하거나 일부 값을 변경하는 진입점이다. Spring Boot 문서는 엔드포인트가 HTTP와 JMX로 노출될 수 있고, 웹으로 노출되는 엔드포인트는 `management.endpoints.web.exposure.include`와 `exclude`로 제어한다고 설명한다. 이 내용을 반영해 Actuator를 단순한 “상태 확인 URL”이 아니라 노출 범위가 별도로 관리되는 운영 인터페이스로 다룬다.

`HealthIndicator`는 `health` 엔드포인트가 사용하는 상태 제공자다. 데이터베이스, Redis, 디스크 공간, 메시지 브로커처럼 애플리케이션이 의존하는 자원의 상태가 `UP`, `DOWN`, `OUT_OF_SERVICE`, `UNKNOWN`으로 합쳐진다. Kubernetes liveness/readiness 문서는 프로브가 컨테이너 재시작과 트래픽 수신 여부를 결정한다고 설명하므로, Actuator health group은 단순 생존 여부와 실제 요청 처리 준비 여부를 분리하는 기준이 된다.

Micrometer는 Actuator 메트릭의 계측 계층이다. `Counter`, `Gauge`, `Timer`, `DistributionSummary` 같은 meter는 JVM 메모리, HTTP 요청 지연, 커넥션 풀 사용량, GC pause, Tomcat thread 상태를 수집한다. Prometheus 포맷을 쓰려면 `micrometer-registry-prometheus`를 추가하고 `/actuator/prometheus`를 노출해야 하며, 이때 label/tag 설계가 cardinality 폭증을 만들 수 있다.

## 동작 원리

Actuator starter가 클래스패스에 있으면 Spring Boot는 `EndpointDiscoverer` 계열을 통해 `@Endpoint`, `@WebEndpoint`, `HealthIndicator`, `MeterBinder` 등을 발견한다. 발견된 엔드포인트는 기본적으로 모두 애플리케이션 컨텍스트에 등록되지만, HTTP로 공개되는 범위는 별도 설정으로 걸러진다. 그래서 “bean으로 존재한다”와 “인터넷에서 접근 가능하다”는 같은 말이 아니다.

`/actuator/health` 요청이 들어오면 health endpoint는 등록된 `HealthContributor`를 호출하고 결과를 집계한다. 예를 들어 JDBC가 있으면 DataSource health check가 검증 쿼리 또는 커넥션 검사를 수행하고, Redis가 있으면 PING 같은 연결 확인을 수행한다. readiness group이 `DOWN`이면 로드밸런서나 Kubernetes Service가 해당 파드로 트래픽을 보내지 않게 만들 수 있다.

`/actuator/metrics/http.server.requests`는 HTTP 서버 요청을 `Timer`로 기록한 결과다. URI, method, status, exception, outcome 같은 tag가 붙으며, Prometheus로 내보낼 때는 `_count`, `_sum`, `_max` 등으로 변환된다. 이 메트릭으로 p95 지연 시간을 계산하려면 histogram 또는 percentile 설정이 필요하며, 단순 평균만 보면 짧은 요청이 긴 꼬리 지연을 가릴 수 있다.

## 백엔드 실무 연결

운영 서버에서는 Actuator를 배포 자동화와 장애 대응의 공통 접점으로 둔다. 배포 직후 readiness가 `UP`이 되기 전까지 로드밸런서에 붙이지 않고, 배포 후 `/actuator/metrics/jvm.memory.used`, `/actuator/metrics/hikaricp.connections.active`, `/actuator/metrics/http.server.requests`를 확인해 메모리 누수, DB 풀 고갈, 특정 API 지연을 좁힌다.

Spring Boot 공식 문서는 Kubernetes probe 전용으로 `liveness`와 `readiness` health group을 제공한다고 설명한다. 이 내용을 반영하면 결제 서버에서 DB 마이그레이션 때문에 일시적으로 DB 연결이 실패할 때 liveness를 `UP`으로 유지하고 readiness만 `DOWN`으로 내려 컨테이너 재시작 폭주를 막을 수 있다.

Netflix 기술 블로그는 Atlas와 Spectator 기반 관측에서 차원(tag) 기반 메트릭으로 대규모 서비스를 분석한다고 설명한다. Actuator/Micrometer도 같은 관점으로 `uri`, `status`, `method` tag를 붙이지만, 사용자 ID나 주문 번호 같은 고유값을 tag에 넣으면 시계열 수가 폭증한다. 따라서 실무에서는 `/orders/{orderId}`처럼 URI 템플릿으로 집계되도록 하고, 고유 ID는 로그나 trace로 보낸다.

## 예시

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus,loggers
  endpoint:
    health:
      probes:
        enabled: true
      show-details: when_authorized
  metrics:
    tags:
      application: order-api
```

```bash
curl http://localhost:8080/actuator/health/readiness
curl http://localhost:8080/actuator/metrics/http.server.requests
curl http://localhost:8080/actuator/prometheus | grep hikaricp_connections_active
```

## 흔한 실수

1. 모든 엔드포인트를 외부에 공개한다.

```yaml
management:
  endpoints:
    web:
      exposure:
        include: "*"
```

`env`, `configprops`, `heapdump`, `threaddump`, `loggers`는 내부 설정, 클래스 이름, 환경변수, 스레드 상태를 드러낼 수 있다. 운영망에서는 보안 그룹, 인증, 별도 management port, include 목록을 함께 써야 한다.

2. liveness와 readiness를 같은 DB check로 묶는다.

```yaml
management:
  endpoint:
    health:
      group:
        liveness:
          include: db
```

DB가 잠깐 느려질 때 컨테이너 자체가 재시작되면 복구가 더 느려질 수 있다. liveness는 프로세스가 살아 있는지를, readiness는 요청을 받을 준비가 되었는지를 묻는 질문으로 분리한다.

3. 메트릭 tag에 고유 식별자를 넣는다.

```java
registry.counter("order.created", "orderId", orderId).increment();
```

주문마다 새 시계열이 생겨 Prometheus 저장 비용과 쿼리 비용이 폭증한다. `order.created`는 결과 코드, 결제 수단, 지역처럼 제한된 cardinality 값으로만 tag를 붙인다.

## 체크 질문

- `/actuator/health`가 `UP`이어도 `/actuator/health/readiness`가 `DOWN`일 수 있는 이유는 무엇인가?
- Actuator 엔드포인트가 bean으로 등록된 것과 HTTP로 노출된 것은 어떻게 다른가?
- `http.server.requests` 메트릭에서 URI tag cardinality가 커지는 대표 원인은 무엇인가?
- 운영 환경에서 `show-details: always`가 위험한 이유는 무엇인가?

## 요약

Actuator는 Spring Boot 애플리케이션의 health, metrics, info, loggers, dump 정보를 제공하는 운영 인터페이스다. 핵심은 엔드포인트를 필요한 만큼만 노출하고, liveness/readiness와 Micrometer metric tag를 운영 의도에 맞게 설계하는 것이다.

## 참고 출처

- https://docs.spring.io/spring-boot/reference/actuator/index.html : Actuator 엔드포인트, HTTP/JMX 노출, health와 metrics 구조를 반영했다.
- https://docs.spring.io/spring-boot/reference/actuator/endpoints.html : endpoint exposure, health details, loggers 엔드포인트의 공개 제어 방식을 반영했다.
- https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/ : liveness/readiness probe가 재시작과 트래픽 수신 여부에 미치는 차이를 실무 연결에 반영했다.

## 자체 검수

이 유닛은 `HealthIndicator`, `MeterBinder`, `management.endpoints.web.exposure.include`, `readiness`, `Prometheus`, `Micrometer tag cardinality`처럼 Actuator에만 직접 연결되는 용어와 설정을 중심으로 작성했다. 예시와 흔한 실수도 Actuator 엔드포인트 공개, health group, 메트릭 tag 설계에 한정되어 다른 Spring Boot 주제에 그대로 붙이기 어렵다.
