# RDB와 NoSQL 선택 기준

## 학습 목표

- RDB와 NoSQL을 정합성, 쿼리 패턴, schema 변화, 확장 방식 기준으로 비교할 수 있다.
- ACID transaction, relational join, document modeling, key-value access pattern의 장단점을 이해한다.
- 백엔드에서 저장소 선택을 유행이나 성능 이미지가 아니라 요구사항으로 판단할 수 있다.

## 핵심 개념

RDB는 관계형 schema, SQL, JOIN, transaction, constraint가 강점이다. 데이터 관계가 명확하고 정합성이 중요하며 ad-hoc query가 필요한 업무에 적합하다.

NoSQL은 하나의 제품군이 아니라 여러 저장 모델의 묶음이다. Key-value, document, wide-column, graph 등 모델마다 강점이 다르다. "NoSQL은 빠르다"가 아니라 "특정 access pattern에 맞춰 빠르게 설계할 수 있다"가 더 정확하다.

저장소 선택의 핵심은 access pattern이다. 어떤 key로 읽는가, 어떤 조건으로 검색하는가, transaction이 몇 객체를 묶는가, schema가 얼마나 변하는가, stale data를 허용하는가를 먼저 정한다.

## 동작 원리

RDB는 normalization과 join으로 중복을 줄이고 관계를 질의한다. Index와 optimizer가 다양한 query를 처리한다. 하지만 대규모 horizontal sharding과 복잡한 join을 함께 유지하는 것은 어렵다.

Document DB는 함께 읽는 데이터를 document로 묶어 join을 줄인다. 대신 document boundary를 잘못 잡으면 중복 갱신과 큰 document 문제가 생긴다.

Key-value store는 key를 알 때 매우 단순하고 빠르지만, value 내부 조건 검색이나 관계 탐색에는 약하다. Query flexibility를 포기하고 access pattern에 최적화하는 선택이다.

## 백엔드 실무 연결

주문/결제/정산은 RDB가 기본 선택인 경우가 많다. transaction, foreign key, unique constraint, audit query가 중요하기 때문이다.

상품 카탈로그의 가변 속성은 document DB가 유리할 수 있다. 하지만 재고 차감과 결제 원장은 별도 RDB에 둘 수 있다. 하나의 서비스 안에서도 저장소를 용도별로 나눌 수 있다.

세션, rate limit, 임시 인증 코드는 key-value store가 적합하다. TTL과 단순 key lookup이 요구사항과 잘 맞기 때문이다.

## 예시

```text
주문 원장: RDB
- order, payment, refund 관계
- transaction과 audit 필요

상품 검색 문서: Document/Search
- 카테고리별 속성 다름
- 검색/필터 access pattern 중심

로그인 세션: Key-Value
- sessionId로 직접 조회
- TTL 기반 만료
```

저장소는 서비스 전체에 하나만 고르는 것이 아니라 데이터 성격별로 나눌 수 있다.

## 흔한 실수

- NoSQL을 쓰면 schema 설계가 필요 없다고 생각한다.
  ```json
  {"price":"1000"} / {"price":1000}
  ```
- RDB가 느리다는 이유만으로 캐시를 원본 저장소로 쓴다.
  ```text
  Redis only order storage
  ```
- JOIN이 싫어서 모든 데이터를 중복 저장한다.
  ```json
  userName을 모든 주문/리뷰/댓글 문서에 최신값처럼 복사
  ```

## 체크 질문

1. RDB가 주문/결제/정산에 자주 적합한 이유는 무엇인가?
2. Document DB에서 document boundary를 잘못 잡으면 어떤 문제가 생기는가?
3. Key-value store가 조건 검색에 약한 이유는 무엇인가?
4. 하나의 서비스에서 RDB와 NoSQL을 함께 사용할 때 source of truth를 명확히 해야 하는 이유는 무엇인가?

## 요약

RDB와 NoSQL 선택은 성능 이미지가 아니라 데이터 관계, transaction 요구, access pattern, schema 변화, 정합성 요구로 판단한다. RDB는 관계와 ACID에 강하고, NoSQL은 특정 접근 패턴에 맞춘 확장과 유연한 모델링에 강하다. 백엔드에서는 데이터별 source of truth와 동기화 책임을 명확히 해야 한다.

## 참고 출처

- [MongoDB Documentation - Data Modeling](https://www.mongodb.com/docs/manual/data-modeling/): document modeling과 embedded/reference 선택 기준을 반영했다.
- [Amazon DynamoDB Developer Guide - NoSQL Design](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-modeling-nosql.html): access pattern 중심 NoSQL 설계 관점을 반영했다.
- [PostgreSQL Documentation - Transactions](https://www.postgresql.org/docs/current/tutorial-transactions.html): RDB transaction과 정합성 요구를 선택 기준에 반영했다.

## 자체 검수

이 유닛은 RDB, NoSQL, access pattern, source of truth, transaction, document boundary, key lookup처럼 저장소 선택 기준 전용 개념으로 구성했다. 예시도 주문 원장/상품 검색/세션을 서로 다른 저장소로 나누므로 개별 Redis/MongoDB 유닛과 구별된다.
