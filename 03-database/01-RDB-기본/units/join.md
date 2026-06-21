# JOIN

## 학습 목표

- INNER JOIN, LEFT JOIN, RIGHT JOIN, FULL OUTER JOIN, CROSS JOIN의 결과 차이를 설명할 수 있다.
- join condition, driving table, cardinality, duplicate row 증가를 이해한다.
- 백엔드에서 N+1 문제, 목록 조회, optional relationship을 JOIN으로 해석할 수 있다.

## 핵심 개념

JOIN은 여러 테이블의 행을 관련 조건에 따라 결합하는 SQL 연산이다. 관계형 모델에서 데이터가 정규화되어 여러 테이블로 나뉘기 때문에, 조회 시에는 JOIN으로 필요한 정보를 다시 조합한다.

INNER JOIN은 양쪽 조건이 모두 맞는 행만 반환한다. LEFT JOIN은 왼쪽 테이블 행은 유지하고 오른쪽에 매칭이 없으면 오른쪽 컬럼을 null로 채운다. FULL OUTER JOIN은 양쪽의 매칭되지 않은 행까지 모두 보존한다.

JOIN 조건은 보통 외래키 관계를 기반으로 한다. `orders.user_id = users.user_id`처럼 부모와 자식의 key를 연결한다. 조건을 빼먹거나 잘못 쓰면 Cartesian product처럼 행 수가 폭발한다.

Cardinality는 관계의 개수를 말한다. 사용자 1명에 주문 N개가 있으면 `users JOIN orders` 결과에서 사용자 정보는 주문 수만큼 반복된다. 이 반복을 이해하지 못하면 pagination, count, DTO 조립에서 버그가 생긴다.

## 동작 원리

DB optimizer는 JOIN 순서와 알고리즘을 선택한다. Nested loop join, hash join, merge join 같은 방식이 있고, 통계와 인덱스에 따라 계획이 달라진다. SQL에 쓴 테이블 순서가 반드시 실행 순서를 의미하지는 않는다.

LEFT JOIN의 조건 위치는 중요하다. 오른쪽 테이블 조건을 WHERE에 두면 null이 제거되어 INNER JOIN처럼 동작할 수 있다. optional relationship을 보존하려면 조건을 ON에 둘지 WHERE에 둘지 의도를 명확히 해야 한다.

JOIN 결과는 row 기반이다. 1:N 관계를 join하면 N개의 row가 나온다. 애플리케이션에서 parent DTO 하나에 child list를 넣으려면 중복 parent row를 grouping해야 한다.

## 백엔드 실무 연결

N+1 문제는 부모 목록을 조회한 뒤 각 부모마다 자식 조회를 반복하는 문제다. JOIN이나 `WHERE child.parent_id IN (...)`으로 한 번에 가져오면 DB round trip을 줄일 수 있다.

사용자 목록에 마지막 로그인 정보가 없을 수도 있다면 LEFT JOIN이 필요하다. INNER JOIN을 쓰면 로그인 기록이 없는 사용자가 목록에서 사라진다.

JOIN은 pagination과 조심해야 한다. 주문과 주문 라인을 join한 결과에 LIMIT 20을 걸면 주문 20개가 아니라 주문 라인 20개가 잘릴 수 있다. 먼저 주문 ID 페이지를 구하고, 그 ID들의 라인을 별도로 조회하는 방식이 더 안전할 수 있다.

## 예시

```sql
SELECT o.order_id, o.created_at, u.email
FROM orders o
JOIN users u ON u.user_id = o.user_id
WHERE o.status = 'PAID'
ORDER BY o.created_at DESC
LIMIT 20;
```

결제 완료 주문 20건에 사용자 이메일을 붙인다. `orders.user_id`와 `users.user_id` 인덱스/키 관계가 JOIN 성능에 중요하다.

## 흔한 실수

- JOIN 조건을 빼먹어 행 수를 폭발시킨다.
  ```sql
  SELECT * FROM orders o JOIN users u;
  ```
- LEFT JOIN 후 WHERE로 오른쪽 null을 제거한다.
  ```sql
  LEFT JOIN login_logs l ON l.user_id = u.user_id
  WHERE l.created_at > now() - interval '7 days'
  ```
- 1:N JOIN 결과에 바로 pagination한다.
  ```sql
  SELECT * FROM orders o JOIN order_lines l ON l.order_id = o.order_id LIMIT 20;
  ```

## 체크 질문

1. INNER JOIN과 LEFT JOIN은 매칭되지 않은 행을 어떻게 다르게 처리하는가?
2. 1:N JOIN에서 parent row가 반복되는 이유는 무엇인가?
3. LEFT JOIN의 오른쪽 테이블 조건을 WHERE에 두면 어떤 변화가 생길 수 있는가?
4. JOIN pagination에서 주문 수와 주문 라인 수가 섞이는 문제를 어떻게 피할 수 있는가?

## 요약

JOIN은 정규화된 테이블을 조회 시점에 결합하는 SQL 연산이다. INNER/OUTER JOIN은 매칭되지 않은 행 보존 여부가 다르고, 1:N 관계는 결과 row를 증가시킨다. 백엔드에서는 N+1, optional relationship, pagination, DTO grouping을 JOIN 결과 형태와 함께 설계해야 한다.

## 참고 출처

- [PostgreSQL Documentation - Joined Tables](https://www.postgresql.org/docs/current/queries-table-expressions.html#QUERIES-JOIN): INNER/OUTER/CROSS JOIN과 joined table semantics를 반영했다.
- [MySQL 8.4 Reference Manual - JOIN Clause](https://dev.mysql.com/doc/refman/8.4/en/join.html): MySQL JOIN syntax와 table reference 설명을 반영했다.
- [PostgreSQL Documentation - Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html): JOIN 실행 계획과 optimizer 관찰의 필요성을 반영했다.

## 자체 검수

이 유닛은 INNER JOIN, LEFT JOIN, join condition, cardinality, N+1, joined row duplication, pagination처럼 JOIN 전용 개념으로 구성했다. 예시도 주문-사용자 결합과 1:N pagination 문제라 GROUP BY나 서브쿼리 유닛과 구별된다.
