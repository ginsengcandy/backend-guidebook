# Key-Value Store

## 학습 목표

- Key-Value Store가 key로 value를 직접 조회하는 단순한 저장 모델임을 설명할 수 있다.
- key design, namespace, TTL, atomic operation, hot key를 이해한다.
- 백엔드에서 세션, 캐시, idempotency key, feature flag 저장에 key-value 모델을 적용할 수 있다.

## 핵심 개념

Key-Value Store는 key를 주면 value를 반환하는 저장 모델이다. value 내부 구조를 DB가 깊게 이해하지 않아도 되므로 접근 패턴이 단순하고 빠른 경우가 많다.

Key 설계가 곧 schema 설계다. `session:{sessionId}`, `user:{userId}:profile`, `idempotency:{key}`처럼 namespace와 식별자를 명확히 두어 충돌을 피한다.

TTL은 key-value store에서 자주 쓰인다. 세션 만료, 인증 코드 만료, rate limit window에 적합하다. 하지만 TTL은 데이터가 사라지는 정책이므로 영구 보존 데이터에 무심코 쓰면 안 된다.

Hot key는 특정 key에 요청이 몰리는 현상이다. 인기 상품 재고 key, 전체 랭킹 key, 글로벌 설정 key가 hot key가 되면 단일 shard나 단일 node에 부하가 집중된다.

## 동작 원리

Key lookup은 보통 hash table이나 partitioning key를 통해 저장 위치를 찾는다. 분산 key-value store에서는 key hash가 shard를 결정할 수 있다. 따라서 key prefix와 hashing 방식이 데이터 분산에 영향을 준다.

Atomic operation은 key 단위 정합성에 유용하다. `putIfAbsent`, `SET NX`, conditional write 같은 기능으로 중복 요청 처리나 lock 유사 패턴을 만들 수 있다.

범위 검색이나 복잡한 조건 검색은 key-value model에 맞지 않는다. key를 모르면 value를 찾기 어렵고, value 내부 field로 ad-hoc query를 하려면 별도 index나 다른 저장소가 필요하다.

## 백엔드 실무 연결

Idempotency key 저장은 key-value와 잘 맞는다. 요청 key를 저장하고 이미 처리된 key면 기존 결과를 반환한다. 단, key TTL과 결제/주문 보존 기간을 맞춰야 한다.

Feature flag도 key-value로 표현하기 쉽다. 하지만 전체 요청이 매번 같은 flag key를 읽으면 hot key가 될 수 있어 local cache나 push 기반 갱신을 고려한다.

Session store는 key-value의 대표 사례다. session id로 사용자 상태를 바로 찾는다. 다만 세션 value가 커지면 네트워크와 serialization 비용이 커진다.

## 예시

```text
SET idempotency:payment:req-123 '{"paymentId":99,"status":"APPROVED"}' EX 86400
GET idempotency:payment:req-123
SETNX verification:email:user-42 381204
```

Key는 용도와 식별자가 드러나도록 설계한다. TTL은 업무상 재시도 가능 기간과 맞춘다.

## 흔한 실수

- key naming 규칙 없이 저장한다.
  ```text
  SET 42 "..."
  ```
- value 내부 field로 검색하려고 한다.
  ```text
  모든 session 중 role=ADMIN 찾기
  ```
- hot key를 고려하지 않는다.
  ```text
  GET global:ranking 매 요청 호출
  ```

## 체크 질문

1. Key-value store에서 key 설계가 schema 설계와 비슷한 이유는 무엇인가?
2. TTL은 어떤 데이터에 적합하고 어떤 데이터에는 위험한가?
3. Hot key는 분산 저장소에서 어떤 병목을 만드는가?
4. Value 내부 조건 검색이 필요하면 key-value model이 왜 불리한가?

## 요약

Key-Value Store는 key 기반 직접 조회에 특화된 단순한 저장 모델이다. 세션, 캐시, 인증 코드, idempotency key처럼 key를 알고 접근하는 데이터에 적합하다. 반면 ad-hoc query, 복잡한 조건 검색, 관계 탐색에는 별도 인덱스나 다른 저장소가 필요하다.

## 참고 출처

- [Redis Documentation - Data types](https://redis.io/docs/latest/develop/data-types/): key 기반 자료구조 저장 모델을 반영했다.
- [Amazon DynamoDB Developer Guide - Core components](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html): partition key와 key-value/document 접근 모델을 반영했다.
- [Memcached Wiki - Overview](https://github.com/memcached/memcached/wiki/Overview): 단순 key-value cache 모델을 설명하는 배경으로 반영했다.

## 자체 검수

이 유닛은 key design, namespace, TTL, atomic operation, hot key, direct lookup처럼 Key-Value Store 전용 개념으로 구성했다. 예시도 idempotency/session/verification key라 Redis 구현 유닛과 겹치지 않게 저장 모델 자체에 집중한다.
