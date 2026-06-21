# 반정규화

## 학습 목표

- 반정규화가 읽기 성능이나 단순화를 위해 의도적으로 중복을 저장하는 설계임을 설명할 수 있다.
- 정규화되지 않은 설계와 반정규화의 차이를 구분할 수 있다.
- 백엔드에서 집계 컬럼, snapshot, materialized view, read model을 사용할 때 정합성 비용을 판단할 수 있다.

## 핵심 개념

반정규화는 이미 정규화된 모델에서 성능이나 조회 단순화를 위해 일부 중복을 의도적으로 추가하는 전략이다. 단순히 처음부터 중복을 마구 저장하는 "비정규 설계"와 다르다.

Wikipedia의 반정규화 설명은 read performance를 높이기 위해 redundant copy나 grouping을 추가하지만 write performance와 consistency 비용을 지불한다고 정리한다. 이 유닛은 그 trade-off를 주문 조회수, 댓글 수, 상품명 snapshot 사례에 반영했다.

대표 사례는 집계 컬럼, snapshot 컬럼, materialized view, read model이다. 게시글의 `comment_count`, 상품 카드의 `review_average`, 주문 라인의 `product_name_snapshot`은 모두 조회를 쉽게 하지만 원본 변경과 동기화 문제가 생긴다.

## 동작 원리

정규화된 설계에서는 댓글 수를 매번 `COUNT(*)`로 계산할 수 있다. 반정규화하면 `posts.comment_count`를 저장하고 댓글 생성/삭제 때 값을 갱신한다. 읽기는 빨라지지만 쓰기 경로가 복잡해진다.

Snapshot은 정합성 의미가 다르다. 주문 당시 상품명은 현재 상품명과 달라도 된다. 이 경우 중복이라기보다 시점 사실을 저장하는 것이다. 반면 현재 사용자 이름을 여러 테이블에 복사해 최신 상태처럼 쓰려면 동기화가 필요하다.

Materialized view는 조회 결과를 미리 저장한다. DB가 refresh를 관리할 수도 있고, 애플리케이션이 별도 read table을 갱신할 수도 있다. refresh 주기와 stale data 허용 범위가 설계의 핵심이다.

## 백엔드 실무 연결

게시글 목록에서 댓글 수를 매번 join/count하면 인기 게시판에서 DB 부하가 커질 수 있다. `comment_count`를 저장하면 목록 조회는 단순해지지만 댓글 생성/삭제 transaction에서 counter 갱신과 실패 복구를 설계해야 한다.

주문 라인에 상품명과 판매가를 snapshot으로 저장하는 것은 흔히 필요하다. 상품명이 나중에 바뀌어도 과거 영수증은 구매 당시 정보를 보여줘야 한다. 이 경우 반정규화의 정합성 목표는 "현재 상품과 일치"가 아니라 "주문 시점 사실 보존"이다.

검색/조회 전용 read model은 CQRS 스타일로 만들 수 있다. 쓰기 모델과 읽기 모델이 분리되면 조회는 빨라지지만 eventual consistency와 재빌드 전략이 필요하다.

## 예시

```sql
CREATE TABLE posts (
    post_id BIGINT PRIMARY KEY,
    title VARCHAR(200) NOT NULL,
    comment_count BIGINT NOT NULL DEFAULT 0
);

UPDATE posts
SET comment_count = comment_count + 1
WHERE post_id = ?;
```

댓글 수를 저장하면 목록 조회에서 COUNT를 피할 수 있다. 대신 댓글 insert와 counter update의 transaction 처리, 실패 시 재집계 배치가 필요하다.

## 흔한 실수

- 반정규화를 정합성 계획 없이 적용한다.
  ```sql
  users.name, orders.user_name, reviews.user_name -- 동기화 정책 없음
  ```
- snapshot과 최신 복사본을 혼동한다.
  ```sql
  order_lines.product_name -- 구매 시점명인지 현재명인지 이름만으로 불명확
  ```
- counter 갱신을 read-modify-write로 처리해 lost update를 만든다.
  ```sql
  SELECT comment_count FROM posts;
  UPDATE posts SET comment_count = ?;
  ```

## 체크 질문

1. 반정규화와 애초에 정규화되지 않은 설계는 어떻게 다른가?
2. 집계 컬럼은 읽기와 쓰기 중 어떤 비용을 줄이고 어떤 비용을 늘리는가?
3. 주문 상품명 snapshot은 왜 현재 상품명과 달라도 되는가?
4. Materialized view나 read model을 쓸 때 stale data 허용 범위를 정해야 하는 이유는 무엇인가?

## 요약

반정규화는 읽기 성능, 조회 단순화, 시점 사실 보존을 위해 중복을 의도적으로 저장하는 설계다. 대신 write path, 동기화, 재집계, stale data 허용 범위를 책임져야 한다. 백엔드에서는 집계 컬럼, snapshot, materialized view, read model을 쓸 때 정합성 목표를 먼저 명확히 해야 한다.

## 참고 출처

- [Denormalization - Wikipedia](https://en.wikipedia.org/wiki/Denormalization): read performance 향상과 write/consistency trade-off 설명을 반영했다.
- [PostgreSQL Documentation - Materialized Views](https://www.postgresql.org/docs/current/rules-materializedviews.html): materialized view가 조회 결과를 저장하고 refresh가 필요하다는 설명을 반영했다.
- [Microsoft - CQRS pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs): read/write model 분리와 eventual consistency 관점을 read model 설명에 반영했다.

## 자체 검수

이 유닛은 denormalization, redundant copy, snapshot, materialized view, read model, stale data, counter cache처럼 반정규화 전용 개념으로 구성했다. 예시도 댓글 수 counter와 주문 시점 상품명이라 정규화 유닛과 반대 trade-off를 명확히 다룬다.
