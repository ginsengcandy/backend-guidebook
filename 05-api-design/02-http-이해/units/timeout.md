# Timeout

## 학습 목표

Timeout이 네트워크 호출과 서버 작업의 최대 대기 시간을 제한해 장애 전파를 막는 장치임을 이해한다. Connect timeout, read timeout, write timeout, request timeout, idle timeout, server timeout, deadline 전파를 설명할 수 있어야 한다.

## 핵심 개념

Connect timeout은 TCP 연결을 맺기까지 기다리는 시간이다. 대상 서버가 죽었거나 네트워크가 막혔을 때 빠르게 실패하게 한다. Read timeout은 요청을 보낸 뒤 응답 데이터를 기다리는 시간이고, write timeout은 요청 body 전송을 기다리는 시간이다.

Request timeout은 전체 요청 처리 시간 제한이다. 백엔드 내부에서는 DB query timeout, HTTP client timeout, message processing timeout이 각각 필요하다. 하나만 설정하면 다른 계층에서 무한 대기가 남을 수 있다.

Deadline은 남은 시간 예산을 downstream으로 전달하는 방식이다. 클라이언트 요청 전체 SLA가 2초라면 서비스 A가 1.5초를 쓴 뒤 서비스 B에 2초 timeout을 주는 것은 무의미하다. 남은 시간을 계산해 더 짧은 timeout을 넘겨야 한다.

Timeout은 retry와 함께 설계한다. timeout이 너무 길면 thread와 connection이 오래 묶이고, 너무 짧으면 정상 요청도 실패한다. retry를 붙이면 총 소요 시간은 timeout 곱하기 시도 횟수에 backoff까지 더해진다.

## 동작 원리

HTTP client는 연결 생성, 요청 전송, 응답 대기 단계마다 timer를 둔다. timer가 만료되면 예외를 던지고 connection을 닫거나 pool에서 제거한다. 서버는 이미 요청을 처리 중일 수 있으므로 클라이언트 timeout은 서버 작업 취소를 보장하지 않는다.

서버 측 timeout은 request processing thread가 너무 오래 점유되는 것을 막는다. Tomcat, servlet async timeout, gateway timeout, DB statement timeout이 서로 다른 계층에서 동작한다. 앞단 gateway timeout이 30초인데 백엔드가 60초 작업하면 클라이언트는 504를 받고 서버는 뒤늦게 작업을 끝낼 수 있다.

Timeout 발생 후 부작용이 있는 작업은 결과 불확실성이 생긴다. 결제 승인 timeout이 났어도 PG에서는 승인됐을 수 있다. 이런 작업은 idempotency key와 상태 조회/reconciliation이 필요하다.

## 백엔드 실무 연결

주문 서비스가 재고, 쿠폰, 결제 세 서비스를 순차 호출한다면 각 호출 timeout의 합이 API SLA를 넘지 않아야 한다. 재고 300ms, 쿠폰 300ms, 결제 1s처럼 예산을 나누고, 실패 시 보상이나 fallback을 정한다.

AWS Builders Library는 timeout, retry, backoff, jitter를 장애 전파 방지의 핵심으로 설명한다. 이 내용을 반영하면 downstream p99 latency에 네트워크 여유를 더해 timeout을 잡고, timeout 후 무작정 재시도하지 않는다.

gRPC와 Envoy 같은 시스템은 deadline propagation을 지원한다. HTTP REST에서도 `X-Request-Timeout`이나 `grpc-timeout`에 준하는 내부 header를 쓰는 팀이 있지만, 신뢰 경계와 단위 표준을 명확히 해야 한다.

## 예시

```java
WebClient client = WebClient.builder()
        .clientConnector(new ReactorClientHttpConnector(
                HttpClient.create()
                        .option(ChannelOption.CONNECT_TIMEOUT_MILLIS, 500)
                        .responseTimeout(Duration.ofSeconds(2))))
        .build();
```

```sql
set statement_timeout = '1500ms';
```

## 흔한 실수

1. HTTP client timeout을 설정하지 않는다.

```java
RestTemplate restTemplate = new RestTemplate();
```

downstream 장애 때 thread가 오래 묶일 수 있다. connect/read timeout을 명시한다.

2. Gateway timeout보다 백엔드 작업 timeout을 길게 둔다.

클라이언트는 이미 504를 받았는데 서버가 계속 작업한다. 앞단 timeout과 내부 timeout을 정렬한다.

3. Timeout 후 같은 POST를 안전장치 없이 재시도한다.

중복 주문/결제가 생길 수 있다. idempotency key를 사용한다.

4. 모든 downstream에 같은 timeout을 둔다.

빠른 캐시 조회와 느린 결제 승인에 같은 5초를 주면 장애 탐지가 늦다. 의존성별 latency와 중요도를 반영한다.

## 체크 질문

- Connect timeout과 read timeout은 어떤 단계의 대기 시간을 제한하는가?
- 클라이언트 timeout이 서버 작업 취소를 보장하지 않는 이유는 무엇인가?
- Timeout과 retry를 함께 설계해야 하는 이유는 무엇인가?
- Deadline propagation이 필요한 대표 상황은 무엇인가?

## 요약

Timeout은 네트워크와 서버 작업의 무한 대기를 끊어 장애 전파를 줄이는 장치다. connect/read/request/DB timeout을 계층별로 맞추고, retry와 idempotency, deadline 전파까지 함께 설계해야 한다.

## 참고 출처

- https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/ : timeout 설정, retry, backoff, 장애 전파 방지 실무 원칙을 반영했다.
- https://www.rfc-editor.org/rfc/rfc9110 : HTTP 요청/응답과 connection 처리의 기본 의미를 반영했다.
- https://docs.spring.io/spring-framework/reference/web/webflux-webclient/client-builder.html : Spring WebClient timeout 설정과 HTTP client 연결 구성을 반영했다.

## 자체 검수

이 유닛은 connect/read/write/request timeout, deadline, gateway timeout, DB statement timeout처럼 시간 제한에 특화했다. 예시와 실수도 timeout 미설정, 504 뒤 서버 작업, timeout 후 POST 재시도 문제에 집중되어 Retry나 Keep-Alive 문서와 구별된다.
