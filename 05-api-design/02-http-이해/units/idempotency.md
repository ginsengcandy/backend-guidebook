# Idempotency

## 학습 목표

멱등성이 같은 요청을 여러 번 수행해도 최종 서버 상태가 같다는 성질임을 이해한다. HTTP method의 idempotent 속성, POST idempotency key, 중복 결제 방지, request fingerprint, replay 처리, 저장소 TTL을 설계할 수 있어야 한다.

## 핵심 개념

Idempotency는 재시도 안전성과 연결된다. RFC 9110은 PUT, DELETE 같은 method를 idempotent로 정의하지만, POST는 일반적으로 그렇지 않다. 같은 POST 주문 생성 요청이 두 번 처리되면 주문이 두 개 생길 수 있으므로 별도 장치가 필요하다.

Idempotency-Key는 클라이언트가 중복 시도를 식별하기 위해 보내는 고유 값이다. 서버는 key와 요청 fingerprint를 저장하고, 같은 key가 다시 오면 이전 결과를 반환하거나 처리 중 상태를 알려준다. 결제, 주문, 송금처럼 중복 실행이 치명적인 API에서 중요하다.

Request fingerprint는 같은 key가 다른 요청 body와 섞이는 것을 막는다. key만 같고 금액이나 상품이 다르면 409 또는 422로 거절해야 한다. 그렇지 않으면 클라이언트 버그가 이전 결과를 잘못 재사용하게 된다.

TTL은 idempotency record 보관 기간이다. 무기한 저장하면 테이블이 커지고, 너무 짧으면 늦은 재시도를 막지 못한다. 결제 승인처럼 외부 timeout이 긴 작업은 충분한 TTL이 필요하다.

## 동작 원리

POST 요청이 들어오면 서버는 `Idempotency-Key`와 사용자/리소스 scope를 조합해 저장소에서 기존 record를 찾는다. 없으면 processing 상태로 record를 만들고 실제 업무를 수행한다. 성공 또는 실패 결과를 저장한 뒤 응답한다.

동일 key 요청이 다시 들어오면 fingerprint를 비교한다. 같고 완료 상태면 저장된 status/body를 재전송한다. 처리 중이면 409 Conflict 또는 202 Accepted로 아직 진행 중임을 알릴 수 있다.

분산 서버에서는 idempotency 저장소가 원자성을 제공해야 한다. Redis `SET NX`, DB unique constraint, transaction을 사용해 같은 key가 동시에 들어와도 하나만 업무 로직을 실행하게 만든다.

## 백엔드 실무 연결

결제 승인 API에서 클라이언트가 timeout을 받았다고 같은 요청을 재시도할 수 있다. 서버는 이미 PG 승인까지 끝났다면 같은 승인 결과를 반환해야지 두 번째 승인 요청을 보내면 안 된다. idempotency key는 payment id와 함께 unique하게 저장한다.

Stripe 문서는 idempotency key를 모든 POST 요청에 사용할 수 있고, 같은 key의 결과를 저장해 재시도에 반환한다고 설명한다. 이 실무 사례를 반영하면 key 저장 시 request parameter 비교와 TTL cleanup을 함께 설계한다.

HTTPAPI Idempotency-Key draft는 header의 표준화된 의미와 fingerprint/replay 고려를 다룬다. 내부 API라도 이 명칭을 따르면 gateway와 문서화에서 일관성을 얻을 수 있다.

## 예시

```http
POST /payments/pay_123/captures
Idempotency-Key: 32b9d5b1-59a8-4a73-87e1-712f20f84a01
Content-Type: application/json

{"amount": 50000}
```

```sql
create unique index uq_idempotency
on idempotency_records(user_id, idempotency_key);
```

## 흔한 실수

1. Key만 저장하고 요청 본문을 비교하지 않는다.

```text
same key, different amount -> previous response
```

다른 요청이 같은 결과로 처리된다. fingerprint를 저장하고 다르면 거절한다.

2. 중복 요청을 애플리케이션 메모리로만 막는다.

서버가 여러 대면 다른 인스턴스에서 동시에 실행된다. DB/Redis 같은 공유 저장소와 원자적 생성이 필요하다.

3. 모든 실패 응답을 재사용한다.

일시적 500을 저장해 계속 반환하면 복구 후에도 실패가 고정된다. 저장할 실패 범위와 재시도 정책을 정한다.

4. TTL cleanup을 하지 않는다.

idempotency table이 계속 증가한다. 업무 위험 기간에 맞춘 TTL과 삭제 job을 둔다.

## 체크 질문

- POST 요청이 기본적으로 멱등하지 않은 이유는 무엇인가?
- Idempotency-Key와 request fingerprint를 함께 저장하는 이유는 무엇인가?
- 분산 서버에서 중복 실행을 막으려면 저장소에 어떤 특성이 필요한가?
- 처리 중인 동일 key 재요청에는 어떤 응답 전략을 쓸 수 있는가?

## 요약

멱등성은 timeout과 재시도 상황에서 중복 실행을 막는 핵심 성질이다. POST API에는 Idempotency-Key, fingerprint, 원자적 저장, 결과 재사용, TTL cleanup을 설계해야 결제와 주문 중복을 방지할 수 있다.

## 참고 출처

- https://www.rfc-editor.org/rfc/rfc9110 : HTTP method의 idempotent 속성을 반영했다.
- https://docs.stripe.com/api/idempotent_requests : POST 요청 idempotency key 저장과 결과 재사용 실무 사례를 반영했다.
- https://datatracker.ietf.org/doc/html/draft-ietf-httpapi-idempotency-key-header : Idempotency-Key header, fingerprint, replay 고려사항을 반영했다.

## 자체 검수

이 유닛은 idempotency key, request fingerprint, replay, TTL, 원자적 중복 방지처럼 멱등성 설계 전용 개념으로 작성했다. 예시와 실수도 결제 승인 중복, 같은 key 다른 body, 분산 저장소 문제에 집중되어 Retry 유닛과 구별된다.
