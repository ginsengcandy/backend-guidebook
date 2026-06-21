# Retry

## 학습 목표

Retry가 일시적 실패를 복구할 수 있지만 중복 실행과 부하 증폭을 만들 수 있다는 점을 이해한다. Retryable error, exponential backoff, jitter, retry budget, idempotent operation, 429/503 `Retry-After`를 설명할 수 있어야 한다.

## 핵심 개념

Retry는 실패한 요청을 다시 시도하는 전략이다. 네트워크 순간 오류, 502/503/504, connection reset, rate limit 같은 일시적 실패에는 도움이 될 수 있다. 하지만 validation 실패 400, 인증 실패 401, 권한 부족 403은 재시도해도 해결되지 않는다.

Exponential backoff는 재시도 간격을 점점 늘리는 방식이다. 모든 클라이언트가 즉시 재시도하면 장애가 난 서버에 더 큰 부하를 준다. Jitter는 backoff 시간에 랜덤성을 넣어 동시 재시도 폭주를 줄인다.

Retry budget은 재시도 총량을 제한하는 개념이다. 최대 시도 횟수, 전체 deadline, 동시 재시도 수를 제한하지 않으면 실패율이 높을 때 트래픽이 몇 배로 늘어난다. 특히 서비스 체인 여러 단계가 각각 retry하면 곱셈 효과가 난다.

멱등성은 retry의 전제다. GET, PUT, DELETE는 상대적으로 재시도하기 쉽지만, POST 결제/주문 생성은 idempotency key 없이 재시도하면 중복 실행된다. retry 정책은 method와 endpoint별로 달라야 한다.

## 동작 원리

클라이언트는 실패 유형을 분류한 뒤 retry 가능한 오류만 다시 보낸다. 시도마다 timeout이 적용되고, backoff 대기 후 다음 시도를 한다. 전체 deadline이 지나면 더 이상 시도하지 않고 실패를 반환한다.

서버는 overload 상황에서 429 Too Many Requests 또는 503 Service Unavailable과 `Retry-After` header를 줄 수 있다. 클라이언트는 이 값을 존중해 재시도 시점을 늦춘다. 무시하면 rate limit과 장애 복구를 방해한다.

분산 시스템에서는 retry가 downstream에 도달했는지 알 수 없는 요청을 다시 보내는 행위다. 따라서 서버는 중복 요청을 감지할 수 있어야 하고, 클라이언트는 응답을 못 받았다고 실패 확정으로 간주하지 않아야 한다.

## 백엔드 실무 연결

쿠폰 서비스가 순간적으로 503을 반환하면 주문 서비스는 100ms, 200ms, 400ms backoff와 jitter로 짧게 재시도할 수 있다. 하지만 결제 승인 POST는 idempotency key가 없으면 재시도하지 않고 상태 조회 또는 보상 흐름으로 처리한다.

AWS Builders Library는 retry가 부하를 증폭할 수 있으므로 timeout, backoff, jitter, token bucket을 함께 쓰라고 설명한다. Google SRE 문서도 retry budget과 overload 방지를 강조한다. 이 내용을 적용하면 공통 HTTP client에 endpoint별 retry policy를 등록한다.

실무 관측에서는 original request와 retry attempt를 구분해 로그/메트릭을 남긴다. 성공률만 보면 retry 덕분에 성공한 요청이 감춰지고, downstream은 이미 높은 실패와 부하를 겪고 있을 수 있다.

## 예시

```java
Retry.backoff(3, Duration.ofMillis(100))
        .maxBackoff(Duration.ofSeconds(1))
        .jitter(0.5)
        .filter(error -> error instanceof TimeoutException || error instanceof ServiceUnavailableException);
```

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 30
```

## 흔한 실수

1. 모든 4xx를 재시도한다.

400, 401, 403은 클라이언트 수정 없이는 대개 해결되지 않는다. retryable status를 제한한다.

2. Backoff 없이 즉시 재시도한다.

장애 서버에 트래픽을 더한다. exponential backoff와 jitter를 사용한다.

3. 여러 계층에서 중복 retry한다.

gateway, service client, SDK가 각각 3번 재시도하면 요청이 크게 증폭된다. retry 책임을 조정한다.

4. POST를 idempotency 없이 재시도한다.

주문/결제가 중복 생성될 수 있다. idempotency key 또는 상태 조회 기반 복구를 사용한다.

## 체크 질문

- Retry 가능한 오류와 그렇지 않은 오류를 어떻게 구분할 수 있는가?
- Backoff와 jitter가 장애 중 부하를 줄이는 방식은 무엇인가?
- 여러 계층 retry가 곱셈 효과를 만드는 이유는 무엇인가?
- `Retry-After` header를 존중해야 하는 이유는 무엇인가?

## 요약

Retry는 일시적 실패 복구에 유용하지만, 중복 실행과 부하 증폭을 만들 수 있다. retryable 오류만 대상으로 삼고, backoff/jitter, 전체 deadline, retry budget, idempotency를 함께 적용해야 한다.

## 참고 출처

- https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/ : retry, backoff, jitter, 부하 증폭 위험을 반영했다.
- https://sre.google/sre-book/handling-overload/ : overload 상황에서 retry와 client behavior를 제한하는 관점을 반영했다.
- https://www.rfc-editor.org/rfc/rfc9110 : 429/503, `Retry-After`, HTTP 상태 코드 의미를 반영했다.

## 자체 검수

이 유닛은 retryable error, exponential backoff, jitter, retry budget, Retry-After, idempotent retry처럼 재시도 전략에 특화했다. 예시와 실수도 4xx 재시도, 즉시 재시도, 계층별 중복 retry, POST 중복 문제에 집중되어 Timeout 유닛과 다르다.
