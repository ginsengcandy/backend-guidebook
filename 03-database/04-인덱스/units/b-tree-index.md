# B-Tree 인덱스

## 학습 목표

- B-Tree 인덱스가 정렬된 key 구조로 equality/range/order 조회를 빠르게 한다는 점을 설명할 수 있다.
- root, internal node, leaf node, index scan, random I/O, range scan을 구분할 수 있다.
- 백엔드에서 단건 조회와 범위 조회에 B-Tree 인덱스가 적합한 이유를 판단할 수 있다.

## 핵심 개념

B-Tree 인덱스는 RDB에서 가장 널리 쓰이는 인덱스 구조다. key가 정렬된 트리 형태로 저장되며, root node에서 internal node를 거쳐 leaf node까지 내려가 원하는 key 위치를 찾는다.

PostgreSQL 문서는 B-tree가 equality와 range query에 적합하고, `<`, `<=`, `=`, `>=`, `>` 같은 비교 연산에 사용할 수 있다고 설명한다. 이 유닛은 그 내용을 사용자 ID 단건 조회와 생성일 범위 조회 사례에 반영했다.

B-Tree는 key 순서를 유지하므로 범위 검색과 정렬에 강하다. `WHERE created_at >= ? AND created_at < ?` 같은 조건은 leaf node의 시작 지점을 찾은 뒤 순차적으로 이어 읽을 수 있다.

인덱스는 테이블과 별도 구조다. 인덱스에서 key를 찾은 뒤 실제 row를 읽어야 할 수 있다. 이때 random I/O가 많아지면 결과가 많은 쿼리에서는 sequential scan이 더 나을 수 있다.

## 동작 원리

단건 조회에서는 root에서 key 범위를 비교하며 leaf까지 내려간다. leaf에서 row 위치를 찾고, 필요한 컬럼을 테이블에서 읽는다. 트리 높이가 낮게 유지되므로 많은 row 중에서도 비교 횟수가 제한된다.

범위 조회에서는 시작 key를 찾은 뒤 leaf node를 순서대로 훑는다. 이 특성 때문에 B-Tree는 `BETWEEN`, 반열린 시간 구간, pagination cursor에 잘 맞는다.

INSERT/UPDATE/DELETE는 인덱스도 갱신한다. 새 key가 leaf에 들어가고, node가 가득 차면 split이 발생할 수 있다. 그래서 인덱스는 읽기 성능과 쓰기 비용의 trade-off다.

## 백엔드 실무 연결

로그인 API의 `WHERE email = ?`는 B-Tree unique index와 잘 맞는다. 사용자 수가 늘어도 단건 조회 비용이 안정된다.

주문 내역 조회의 `WHERE user_id = ? AND created_at >= ?`도 B-Tree 인덱스 후보다. 특히 최신순 정렬까지 같이 쓰면 복합 B-Tree 인덱스가 목록 API latency를 크게 줄일 수 있다.

반대로 상태값처럼 결과가 테이블 대부분을 차지하는 조건에서는 인덱스를 타도 이득이 작을 수 있다. B-Tree가 항상 sequential scan보다 빠른 것은 아니다.

## 예시

```sql
CREATE INDEX ix_orders_created_at ON orders (created_at);

EXPLAIN
SELECT order_id, created_at
FROM orders
WHERE created_at >= TIMESTAMP '2026-06-01'
  AND created_at < TIMESTAMP '2026-07-01'
ORDER BY created_at;
```

시간 범위 조건과 정렬 방향이 인덱스 key 순서와 맞으면 range scan과 order 처리에 도움을 줄 수 있다.

## 흔한 실수

- B-Tree를 hash map처럼 equality 전용으로만 이해한다.
  ```sql
  WHERE created_at >= ? AND created_at < ?
  ```
- 결과가 너무 많은 조건에도 인덱스가 항상 빠르다고 생각한다.
  ```sql
  WHERE status IN ('CREATED', 'PAID') -- 대부분 row가 해당될 수 있음
  ```
- 쓰기 비용을 고려하지 않고 인덱스를 계속 추가한다.
  ```sql
  CREATE INDEX ix_orders_col1 ON orders(col1);
  CREATE INDEX ix_orders_col2 ON orders(col2);
  ```

## 체크 질문

1. B-Tree 인덱스가 range query에 적합한 이유는 무엇인가?
2. 인덱스 scan이 항상 sequential scan보다 빠르지 않은 이유는 무엇인가?
3. INSERT가 많을 때 인덱스가 쓰기 비용을 늘리는 이유는 무엇인가?
4. 시간 구간 조회는 왜 반열린 조건과 B-Tree가 잘 맞는가?

## 요약

B-Tree 인덱스는 정렬된 key 트리로 equality, range, order query를 빠르게 처리한다. root/internal/leaf node를 따라 key를 찾고, 범위 조회는 leaf 순서를 활용한다. 백엔드에서는 단건 조회와 시간 범위 조회에 강하지만, 결과가 너무 많거나 쓰기 부하가 큰 테이블에서는 trade-off를 확인해야 한다.

## 참고 출처

- [PostgreSQL Documentation - B-Tree Indexes](https://www.postgresql.org/docs/current/btree.html): B-Tree가 equality/range 연산에 사용되는 방식을 반영했다.
- [PostgreSQL Documentation - Indexes](https://www.postgresql.org/docs/current/indexes.html): 인덱스가 query 성능과 쓰기 비용에 미치는 영향을 반영했다.
- [MySQL 8.4 Reference Manual - B-Tree Index Characteristics](https://dev.mysql.com/doc/refman/8.4/en/index-btree-hash.html): MySQL B-Tree 인덱스의 비교/range lookup 특성을 반영했다.

## 자체 검수

이 유닛은 B-Tree, root node, leaf node, range scan, index scan, random I/O처럼 B-Tree 인덱스 전용 용어로 구성했다. 예시도 시간 범위 조회와 B-Tree scan을 직접 연결하므로 복합 인덱스나 LIKE 검색 유닛에 그대로 붙일 수 없다.
