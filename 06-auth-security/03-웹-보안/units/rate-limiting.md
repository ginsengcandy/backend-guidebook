# Rate Limiting

## 학습 목표

Rate Limiting이 클라이언트나 사용자별 요청 속도를 제한해 남용, 비용 폭증, 장애 전파를 줄이는 제어임을 이해한다. Token bucket, leaky bucket, fixed window, sliding window, 429, Retry-After, key selection을 설명할 수 있어야 한다.

## 핵심 개념

Rate limiting은 일정 시간 동안 허용되는 요청 수를 제한한다. 로그인, 검색, 결제, SMS 발송, 파일 업로드처럼 비용이 크거나 남용 가능한 API에 필요하다. 제한 기준은 IP, user id, API key, tenant id, endpoint 조합이 될 수 있다.

Token bucket은 일정 속도로 token이 채워지고 요청마다 token을 소비하는 방식이다. burst를 어느 정도 허용하면서 평균 속도를 제한할 수 있다. API gateway와 Redis 기반 rate limiter에서 많이 쓰인다.

Fixed window는 분 단위로 count를 세는 단순 방식이다. 구현은 쉽지만 경계 시점에 두 배 burst가 가능하다. Sliding window는 더 부드럽지만 저장과 계산이 복잡하다.

429 Too Many Requests는 rate limit 초과를 알리는 상태 코드다. `Retry-After` header로 언제 다시 시도할지 알려줄 수 있다. 클라이언트가 이를 존중해야 불필요한 재시도 폭주가 줄어든다.

## 동작 원리

요청이 들어오면 서버나 gateway는 rate limit key를 계산한다. 예를 들어 `user:123:/api/sms` 또는 `ip:1.2.3.4:/auth/login`이다. 저장소에서 현재 count/token을 확인하고 허용이면 감소/증가시킨 뒤 upstream으로 보낸다.

분산 환경에서는 모든 인스턴스가 같은 limit 상태를 봐야 한다. Redis atomic increment, Lua script, gateway 내장 limiter를 사용한다. 로컬 메모리만 쓰면 인스턴스 수만큼 limit이 늘어난다.

Rate limit은 인증 전후 기준을 나눠야 한다. 로그인 전에는 IP/device 기반, 로그인 후에는 user/API key 기반 제한이 가능하다. 공격자가 IP를 바꾸는 경우 device fingerprint나 계정 기반 lockout도 함께 필요하다.

## 백엔드 실무 연결

SMS 인증번호 발송 API는 사용자와 전화번호, IP 기준으로 제한해야 한다. 제한이 없으면 공격자가 비용을 폭증시키거나 피해자 번호로 SMS 폭탄을 보낼 수 있다. 검색 API는 tenant별 limit을 둬 한 고객의 과도한 검색이 전체 DB를 압박하지 않게 한다.

OWASP API Security Top 10은 무제한 리소스 소비를 주요 위험으로 다룬다. RFC 6585는 429 상태 코드를 정의하고, RFC 9110은 Retry-After 의미를 설명한다. 이 내용을 반영해 API 문서에 limit 기준과 초과 응답을 명시한다.

## 예시

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 60
Content-Type: application/json

{"code":"RATE_LIMIT_EXCEEDED","detail":"Try again later"}
```

```java
String key = "sms:" + userId + ":" + phoneNumber;
boolean allowed = rateLimiter.tryConsume(key, 1);
if (!allowed) throw new TooManyRequestsException();
```

## 흔한 실수

1. IP 기준만 사용한다.

공유 NAT 사용자가 피해를 보거나 공격자가 IP를 바꾸면 우회된다. user/API key/tenant와 조합한다.

2. 로컬 메모리 limiter만 둔다.

서버가 10대면 제한도 10배가 된다. 공유 저장소나 gateway limiter를 사용한다.

3. 비용 큰 API에 limit을 두지 않는다.

SMS, 이메일, 검색, 파일 변환 비용이 폭증할 수 있다. 비용 기준으로 우선순위를 둔다.

4. 429에 재시도 정보를 주지 않는다.

클라이언트가 즉시 반복 호출할 수 있다. `Retry-After`나 reset time을 제공한다.

## 체크 질문

- Token bucket이 fixed window보다 burst 처리에 유리한 이유는 무엇인가?
- Rate limit key를 IP 하나로만 잡으면 어떤 문제가 생기는가?
- 분산 서버에서 로컬 메모리 limiter가 부정확한 이유는 무엇인가?
- 429와 `Retry-After`는 클라이언트 재시도에 어떤 정보를 주는가?

## 요약

Rate Limiting은 API 남용과 비용 폭증을 막는 속도 제어다. endpoint 위험도에 따라 key를 설계하고, token bucket 같은 알고리즘과 공유 저장소, 429/Retry-After 응답을 함께 적용해야 한다.

## 참고 출처

- https://owasp.org/API-Security/editions/2023/en/0xa4-unrestricted-resource-consumption/ : API 리소스 소비 제한 필요성을 반영했다.
- https://www.rfc-editor.org/rfc/rfc6585 : 429 Too Many Requests 상태 코드를 반영했다.
- https://www.rfc-editor.org/rfc/rfc9110 : `Retry-After` header 의미를 반영했다.

## 자체 검수

이 유닛은 rate limiting, token bucket, fixed/sliding window, 429, Retry-After, limit key처럼 요청 속도 제한에 특화했다. 예시와 실수도 SMS 비용, 로컬 limiter, IP 기준 한계에 집중되어 Brute Force 방어 유닛과 구별된다.
