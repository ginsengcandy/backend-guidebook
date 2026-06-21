# 커버링 인덱스

## 학습 목표

- 커버링 인덱스가 쿼리에 필요한 컬럼을 인덱스만으로 충족하는 경우임을 설명할 수 있다.
- index-only scan, included column, heap fetch, projection의 관계를 이해한다.
- 백엔드 목록 API에서 읽기 성능과 인덱스 크기의 trade-off를 판단할 수 있다.

## 핵심 개념

커버링 인덱스는 쿼리가 필요한 모든 컬럼을 인덱스가 포함해 테이블 row를 추가로 읽지 않아도 되는 인덱스 설계다. PostgreSQL에서는 visibility 조건이 맞으면 index-only scan이 가능하고, MySQL InnoDB에서도 secondary index가 필요한 컬럼을 포함하면 테이블 접근을 줄일 수 있다.

Projection이 중요하다. `SELECT *`는 많은 컬럼을 요구하므로 커버링이 어렵다. `SELECT order_id, created_at, status`처럼 목록에 필요한 컬럼만 고르면 인덱스만으로 응답할 가능성이 커진다.

Included column은 검색 key는 아니지만 인덱스에 함께 저장해 covering을 돕는 컬럼이다. PostgreSQL은 `INCLUDE` 구문을 지원한다. key 컬럼과 include 컬럼은 정렬/탐색 역할이 다르다.

## 동작 원리

일반 index scan은 인덱스에서 row 위치를 찾고 테이블 heap을 방문해 나머지 컬럼을 읽는다. Index-only scan은 인덱스에 필요한 값이 모두 있고 visibility map 등 조건이 맞을 때 heap 방문을 줄인다.

커버링 인덱스는 읽기를 빠르게 할 수 있지만 인덱스 크기를 키운다. 인덱스가 커지면 cache 효율이 떨어지고 INSERT/UPDATE/DELETE 때 갱신 비용이 늘어난다.

자주 쓰는 가벼운 목록 쿼리에 효과가 크다. 반면 상세 조회처럼 어차피 많은 컬럼을 읽어야 하는 쿼리에는 커버링 효과가 작다.

## 백엔드 실무 연결

주문 목록 API가 `order_id`, `status`, `created_at`, `total_amount`만 보여준다면 이 컬럼들을 포함한 인덱스가 목록 latency를 낮출 수 있다.

커버링을 위해 모든 응답 컬럼을 인덱스에 넣는 것은 위험하다. 사용자 profile처럼 큰 text/json 컬럼을 인덱스에 넣으면 쓰기와 저장 비용이 커진다.

API 응답 DTO를 슬림하게 유지하면 DB 인덱스 설계도 쉬워진다. 목록 DTO와 상세 DTO를 분리하는 이유가 여기에 있다.

## 예시

```sql
CREATE INDEX ix_orders_user_created_cover
ON orders (user_id, created_at DESC)
INCLUDE (order_id, status, total_amount);

SELECT order_id, status, total_amount, created_at
FROM orders
WHERE user_id = ?
ORDER BY created_at DESC
LIMIT 20;
```

검색/정렬 key는 `user_id`, `created_at`이고, 응답에 필요한 나머지 컬럼은 INCLUDE로 보강한다.

## 흔한 실수

- `SELECT *`로 커버링 가능성을 없앤다.
  ```sql
  SELECT * FROM orders WHERE user_id = ?;
  ```
- 큰 컬럼까지 인덱스에 넣는다.
  ```sql
  INCLUDE (description, raw_payload_json)
  ```
- 커버링 인덱스를 쓰기 많은 테이블에 과도하게 추가한다.
  ```sql
  -- 모든 목록 화면마다 별도 covering index 생성
  ```

## 체크 질문

1. 커버링 인덱스와 index-only scan은 어떤 관계인가?
2. Projection을 줄이면 커버링 인덱스 설계가 쉬워지는 이유는 무엇인가?
3. INCLUDE 컬럼은 key 컬럼과 어떤 점에서 다른가?
4. 커버링 인덱스가 쓰기 비용과 저장 공간을 늘리는 이유는 무엇인가?

## 요약

커버링 인덱스는 쿼리에 필요한 컬럼을 인덱스에 모두 포함해 테이블 접근을 줄이는 설계다. 목록 API와 좁은 projection에 효과적이지만, 인덱스 크기와 쓰기 비용이 늘어난다. 백엔드에서는 목록/상세 DTO를 분리하고 자주 호출되는 쿼리에 제한적으로 적용한다.

## 참고 출처

- [PostgreSQL Documentation - Index-Only Scans and Covering Indexes](https://www.postgresql.org/docs/current/indexes-index-only-scans.html): index-only scan, covering index, INCLUDE 컬럼 설명을 반영했다.
- [PostgreSQL Documentation - CREATE INDEX](https://www.postgresql.org/docs/current/sql-createindex.html): `INCLUDE` 옵션과 인덱스 생성 구문을 반영했다.
- [MySQL 8.4 Reference Manual - Covering Indexes](https://dev.mysql.com/doc/refman/8.4/en/glossary.html#glos_covering_index): MySQL glossary의 covering index 개념을 반영했다.

## 자체 검수

이 유닛은 covering index, index-only scan, INCLUDE column, heap fetch, projection처럼 커버링 인덱스 전용 개념으로 구성했다. 예시도 주문 목록 projection에 맞춘 INCLUDE 인덱스라 복합 인덱스 일반 유닛과 다르다.
