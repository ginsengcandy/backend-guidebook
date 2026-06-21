# 인덱스

## 학습 목표

- 인덱스가 테이블 검색을 빠르게 하기 위해 별도 자료구조를 유지한다는 점을 설명할 수 있다.
- B-tree, unique index, composite index, selectivity, index scan, sequential scan을 구분할 수 있다.
- 백엔드에서 WHERE, JOIN, ORDER BY에 맞는 인덱스 필요성을 판단할 수 있다.

## 핵심 개념

인덱스는 테이블의 특정 컬럼 값을 빠르게 찾기 위해 DB가 별도로 유지하는 자료구조다. 책의 색인처럼 전체 페이지를 훑지 않고 원하는 값의 위치를 찾게 해준다.

대부분의 RDBMS에서 기본 인덱스 구조는 B-tree 계열이다. B-tree 인덱스는 정렬된 key 순서를 유지하므로 equality search뿐 아니라 range search, ORDER BY 최적화에도 쓰일 수 있다.

Unique index는 같은 key 값이 중복되지 않도록 보장한다. 이메일 중복 가입 방지처럼 애플리케이션 체크만으로는 race condition이 생기는 경우 DB unique index가 마지막 방어선이 된다.

인덱스는 읽기를 빠르게 하지만 쓰기 비용을 늘린다. INSERT/UPDATE/DELETE 때 테이블뿐 아니라 인덱스도 갱신해야 한다. 사용하지 않는 인덱스가 많으면 write throughput과 storage가 줄어든다.

## 동작 원리

쿼리 optimizer는 통계 정보를 보고 sequential scan과 index scan 중 비용이 낮은 계획을 고른다. 결과 대부분을 읽어야 한다면 인덱스를 타는 것보다 테이블 전체를 순차적으로 읽는 것이 더 빠를 수 있다.

Composite index는 컬럼 순서가 중요하다. `(user_id, created_at)` 인덱스는 특정 user의 created_at range 조회에 유리하지만, `created_at`만 조건으로 둔 쿼리에는 DB와 조건에 따라 덜 유용할 수 있다.

Selectivity는 조건이 얼마나 많은 행을 걸러내는지 나타낸다. 성별처럼 값 종류가 적은 컬럼은 단독 인덱스 효과가 낮을 수 있고, user_id나 email처럼 고유성이 높은 컬럼은 효과가 좋다.

## 백엔드 실무 연결

로그인 API의 `WHERE email = ?`는 unique index가 필요하다. 없으면 사용자 수가 늘수록 full scan이 되고, 동시 로그인 트래픽에서 DB CPU가 상승한다.

주문 목록 API가 `WHERE user_id = ? ORDER BY created_at DESC LIMIT 20`이면 `(user_id, created_at DESC)` 계열 복합 인덱스를 검토한다. WHERE와 ORDER BY를 따로 보지 말고 한 쿼리 패턴으로 봐야 한다.

인덱스는 실행 계획으로 확인한다. "인덱스를 만들었으니 탈 것"이라고 가정하지 않는다. 함수 적용, 타입 불일치, 낮은 selectivity, 통계 부정확성 때문에 optimizer가 다른 계획을 선택할 수 있다.

## 예시

```sql
CREATE UNIQUE INDEX ux_users_email ON users (email);
CREATE INDEX ix_orders_user_created_at ON orders (user_id, created_at DESC);

EXPLAIN
SELECT *
FROM orders
WHERE user_id = 10
ORDER BY created_at DESC
LIMIT 20;
```

첫 인덱스는 이메일 중복을 막고, 두 번째 인덱스는 사용자별 최신 주문 목록 조회를 돕는다.

## 흔한 실수

- 모든 컬럼에 인덱스를 만든다.
  ```sql
  CREATE INDEX ix_orders_memo ON orders (memo);
  ```
- 복합 인덱스 컬럼 순서를 쿼리와 다르게 잡는다.
  ```sql
  CREATE INDEX ix_orders_created_user ON orders (created_at, user_id);
  ```
- 인덱스 컬럼에 함수를 적용해 활용을 어렵게 만든다.
  ```sql
  WHERE DATE(created_at) = '2026-06-16'
  ```

## 체크 질문

1. 인덱스가 읽기를 빠르게 하지만 쓰기를 느리게 할 수 있는 이유는 무엇인가?
2. 복합 인덱스에서 컬럼 순서가 중요한 이유는 무엇인가?
3. Selectivity가 낮은 컬럼의 단독 인덱스가 효과가 작을 수 있는 이유는 무엇인가?
4. 인덱스를 만들고도 실행 계획을 확인해야 하는 이유는 무엇인가?

## 요약

인덱스는 특정 쿼리 패턴을 빠르게 하기 위해 DB가 유지하는 별도 자료구조다. B-tree 인덱스는 equality, range, ordering에 유용하지만 쓰기 비용과 저장 공간을 늘린다. 백엔드에서는 WHERE, JOIN, ORDER BY, LIMIT 조합과 실행 계획을 기준으로 인덱스를 설계한다.

## 참고 출처

- [PostgreSQL Documentation - Indexes](https://www.postgresql.org/docs/current/indexes.html): 인덱스의 목적, B-tree 등 index type, query planner 사용을 반영했다.
- [PostgreSQL Documentation - Multicolumn Indexes](https://www.postgresql.org/docs/current/indexes-multicolumn.html): 복합 인덱스와 컬럼 순서의 중요성을 반영했다.
- [MySQL 8.4 Reference Manual - Optimization and Indexes](https://dev.mysql.com/doc/refman/8.4/en/optimization-indexes.html): MySQL의 인덱스 최적화와 query pattern 관점을 반영했다.

## 자체 검수

이 유닛은 index, B-tree, unique index, composite index, selectivity, sequential scan, index scan, execution plan처럼 인덱스 전용 용어와 사례로 구성했다. 예시도 이메일 unique와 주문 목록 복합 인덱스라 일반 제약조건이나 JOIN 유닛과 구별된다.
