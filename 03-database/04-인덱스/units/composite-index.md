# 복합 인덱스

## 학습 목표

- 복합 인덱스가 여러 컬럼을 하나의 정렬 key로 묶는 구조임을 설명할 수 있다.
- 컬럼 순서, leftmost prefix, equality/range/order 조합을 이해한다.
- 백엔드 목록 API의 WHERE와 ORDER BY에 맞춰 복합 인덱스를 설계할 수 있다.

## 핵심 개념

복합 인덱스는 둘 이상의 컬럼으로 만든 인덱스다. `(user_id, created_at, order_id)` 인덱스는 먼저 `user_id`로 정렬되고, 같은 user 안에서 `created_at`, 그 안에서 `order_id` 순서로 정렬된다.

컬럼 순서는 핵심이다. PostgreSQL 문서는 multicolumn B-tree index에서 앞쪽 컬럼의 equality 조건과 첫 range 조건이 index scan 범위를 줄이는 데 중요하다고 설명한다. 이 내용을 사용자별 최신 주문 조회 예시에 반영했다.

Leftmost prefix는 인덱스의 왼쪽부터 연속된 컬럼 조건이 잘 활용된다는 생각이다. `(user_id, created_at)` 인덱스는 `user_id = ?` 조건에 유용하지만, `created_at = ?`만 있는 쿼리에는 덜 유용할 수 있다.

## 동작 원리

복합 B-Tree는 컬럼들을 이어 붙인 tuple key처럼 정렬한다. `user_id = 10`이면 인덱스에서 user 10 범위만 좁히고, 그 안에서 `created_at` 범위나 정렬을 활용할 수 있다.

Equality 조건은 범위를 강하게 줄인다. Range 조건이 나오면 그 뒤 컬럼은 탐색 범위 축소에는 제한적으로 쓰일 수 있지만, covering이나 정렬에는 여전히 의미가 있을 수 있다. DB별 optimizer 동작을 실행 계획으로 확인한다.

ORDER BY도 복합 인덱스와 맞아야 한다. `WHERE user_id = ? ORDER BY created_at DESC, order_id DESC`이면 `(user_id, created_at DESC, order_id DESC)`가 좋은 후보가 된다.

## 백엔드 실무 연결

주문 목록 API는 `WHERE user_id = ? AND status = ? ORDER BY created_at DESC LIMIT 20`처럼 조건과 정렬이 함께 있다. 인덱스 컬럼 순서는 equality 조건인 user/status와 정렬/범위 컬럼인 created_at을 함께 고려한다.

관리자 검색처럼 optional 조건이 많은 화면은 모든 조합에 복합 인덱스를 만들 수 없다. 실제 사용 빈도와 느린 쿼리 로그를 보고 핵심 조합만 선택한다.

복합 인덱스가 있으면 단일 컬럼 인덱스가 중복일 수 있다. `(user_id, created_at)`이 있으면 `user_id` 단독 조회에도 활용될 수 있으므로 불필요한 `user_id` 단독 인덱스를 정리할 수 있다.

## 예시

```sql
CREATE INDEX ix_orders_user_status_created
ON orders (user_id, status, created_at DESC, order_id DESC);

SELECT order_id, status, created_at
FROM orders
WHERE user_id = 10
  AND status = 'PAID'
ORDER BY created_at DESC, order_id DESC
LIMIT 20;
```

WHERE의 equality 조건과 ORDER BY가 인덱스 컬럼 순서와 맞춰져 있다.

## 흔한 실수

- 컬럼 순서를 쿼리와 무관하게 정한다.
  ```sql
  CREATE INDEX ix ON orders(created_at, user_id);
  ```
- 모든 optional 검색 조건 조합마다 인덱스를 만든다.
  ```sql
  -- status, type, region, grade 조합별 인덱스 폭증
  ```
- 복합 인덱스가 있는데 중복 단일 인덱스를 방치한다.
  ```sql
  CREATE INDEX ix1 ON orders(user_id);
  CREATE INDEX ix2 ON orders(user_id, created_at);
  ```

## 체크 질문

1. 복합 인덱스에서 leftmost prefix가 중요한 이유는 무엇인가?
2. Equality 조건과 range 조건은 인덱스 탐색 범위에 어떻게 다르게 작용하는가?
3. WHERE와 ORDER BY를 함께 보고 복합 인덱스를 설계해야 하는 이유는 무엇인가?
4. Optional 조건이 많은 관리자 화면에서는 인덱스를 어떻게 우선순위화해야 하는가?

## 요약

복합 인덱스는 여러 컬럼을 하나의 정렬 key로 묶는다. 컬럼 순서, equality/range 조건, ORDER BY 방향, LIMIT 패턴이 설계의 핵심이다. 백엔드에서는 실제 API 쿼리 빈도와 실행 계획을 기준으로 핵심 복합 인덱스를 고르고 중복 인덱스를 줄여야 한다.

## 참고 출처

- [PostgreSQL Documentation - Multicolumn Indexes](https://www.postgresql.org/docs/current/indexes-multicolumn.html): 다중 컬럼 인덱스에서 컬럼 순서와 equality/range 조건 효과를 반영했다.
- [PostgreSQL Documentation - Indexes and ORDER BY](https://www.postgresql.org/docs/current/indexes-ordering.html): 인덱스 정렬 순서와 ORDER BY 최적화를 반영했다.
- [MySQL 8.4 Reference Manual - Multiple-Column Indexes](https://dev.mysql.com/doc/refman/8.4/en/multiple-column-indexes.html): leftmost prefix와 복합 인덱스 활용을 반영했다.

## 자체 검수

이 유닛은 composite index, leftmost prefix, column order, equality/range condition, ORDER BY direction처럼 복합 인덱스 전용 개념으로 구성했다. 예시도 사용자별 상태별 최신 주문 조회라 B-Tree 일반 설명이나 카디널리티 유닛과 구별된다.
