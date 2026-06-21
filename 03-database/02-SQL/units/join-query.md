# JOIN 쿼리

## 학습 목표

- INNER JOIN과 OUTER JOIN을 실제 조회 요구사항에 맞게 작성할 수 있다.
- ON 조건과 WHERE 조건의 차이, 1:N row multiplication, duplicate parent 문제를 이해한다.
- 백엔드 목록 API와 상세 API에서 JOIN 쿼리의 결과 shape를 DTO로 안전하게 매핑할 수 있다.

## 핵심 개념

JOIN 쿼리는 둘 이상의 테이블을 조건으로 연결해 한 결과 집합을 만든다. 정규화된 schema에서는 사용자, 주문, 주문 라인, 상품이 분리되어 있으므로 실제 화면이나 API 응답을 만들 때 JOIN이 필요하다.

INNER JOIN은 매칭되는 row만 반환한다. LEFT JOIN은 왼쪽 테이블 row를 보존하고 오른쪽 매칭이 없으면 null로 채운다. Optional relationship을 표현할 때 LEFT JOIN이 중요하다.

ON은 테이블을 연결하는 조건이고, WHERE는 JOIN 결과에서 행을 필터링하는 조건이다. 특히 LEFT JOIN에서는 오른쪽 테이블 조건을 WHERE에 두면 null row가 제거되어 INNER JOIN처럼 바뀔 수 있다.

1:N JOIN은 부모 row를 자식 수만큼 반복한다. 주문 1건에 주문 라인 3개가 있으면 JOIN 결과는 3행이다. 애플리케이션에서 주문 DTO 하나에 라인 리스트를 만들려면 grouping이 필요하다.

## 동작 원리

DB optimizer는 JOIN 순서와 알고리즘을 결정한다. Nested loop join은 한쪽 row마다 다른 쪽을 찾고, hash join은 hash table을 만들어 매칭하며, merge join은 정렬된 입력을 병합한다. 인덱스와 통계가 계획 선택에 큰 영향을 준다.

JOIN 조건의 컬럼 타입이 다르면 암시적 변환 때문에 인덱스를 덜 활용할 수 있다. `orders.user_id`는 BIGINT인데 `users.user_id`가 VARCHAR이면 비교 자체도 이상하고 성능도 나빠진다.

JOIN 결과에 LIMIT을 걸 때는 결과 row 기준이라는 점을 기억해야 한다. 부모 기준 pagination이 필요하면 먼저 부모 ID를 페이지로 자르고, 그 ID에 대해 자식 데이터를 조회하거나 window function을 검토한다.

## 백엔드 실무 연결

주문 목록에 사용자 이메일만 필요하면 주문과 사용자만 JOIN한다. 주문 라인까지 JOIN하면 row가 늘어나 목록 pagination이 깨질 수 있다. 목록과 상세 API의 JOIN 폭을 다르게 가져가는 것이 실용적이다.

N+1 문제를 해결하려고 무조건 큰 JOIN 하나로 합치면 중복 row와 메모리 사용이 늘 수 있다. 부모 목록 쿼리와 자식 IN 쿼리 2개로 나누는 방식이 더 안정적인 경우도 많다.

LEFT JOIN 결과의 null 컬럼은 DTO mapping에서 조심해야 한다. 로그인 기록이 없는 사용자에게 `lastLoginAt`은 null일 수 있지만, 사용자 자체가 없는 것은 아니다.

## 예시

```sql
SELECT o.order_id, o.status, u.email
FROM orders o
JOIN users u ON u.user_id = o.user_id
WHERE o.created_at >= TIMESTAMP '2026-06-01'
ORDER BY o.created_at DESC
LIMIT 20;
```

목록 API에서 필요한 사용자 이메일만 붙인다. 주문 라인까지 한 번에 붙이면 주문 20건이 아니라 JOIN row 20개가 반환될 수 있다.

## 흔한 실수

- LEFT JOIN을 WHERE 조건으로 INNER JOIN처럼 만든다.
  ```sql
  SELECT u.*, l.logged_at
  FROM users u
  LEFT JOIN login_logs l ON l.user_id = u.user_id
  WHERE l.logged_at >= now() - interval '7 days';
  ```
- JOIN으로 중복된 부모 row를 그대로 DTO로 만든다.
  ```java
  rows.stream().map(row -> new OrderDto(row.orderId())).toList();
  ```
- JOIN key 타입을 다르게 설계한다.
  ```sql
  orders.user_id BIGINT
  users.user_id VARCHAR(20)
  ```

## 체크 질문

1. LEFT JOIN의 오른쪽 테이블 조건을 ON에 둘 때와 WHERE에 둘 때 결과가 어떻게 달라질 수 있는가?
2. 1:N JOIN 결과를 부모 DTO 하나로 조립하려면 어떤 후처리가 필요한가?
3. N+1을 해결할 때 큰 JOIN 하나와 IN 쿼리 분리 중 무엇을 기준으로 선택하는가?
4. JOIN key 타입 불일치가 성능과 정확성에 미치는 영향은 무엇인가?

## 요약

JOIN 쿼리는 정규화된 테이블을 조회 요구에 맞게 결합한다. INNER/LEFT JOIN, ON/WHERE 조건, 1:N row multiplication, pagination 영향이 핵심이다. 백엔드에서는 결과 row shape를 DTO shape와 혼동하지 않고, 목록/상세 요구에 맞게 JOIN 폭을 조절해야 한다.

## 참고 출처

- [PostgreSQL Documentation - Joined Tables](https://www.postgresql.org/docs/current/queries-table-expressions.html#QUERIES-JOIN): JOIN 종류와 ON/WHERE 의미를 반영했다.
- [MySQL 8.4 Reference Manual - JOIN Clause](https://dev.mysql.com/doc/refman/8.4/en/join.html): JOIN syntax와 table reference 규칙을 반영했다.
- [PostgreSQL Documentation - Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html): JOIN 계획과 optimizer 선택을 설명하는 데 반영했다.

## 자체 검수

이 유닛은 JOIN query, ON condition, OUTER JOIN, row multiplication, DTO grouping, N+1처럼 JOIN 쿼리 작성 전용 내용으로 구성했다. 예시도 목록 API JOIN 폭과 pagination 문제라 RDB 기본 JOIN 개념보다 실제 SQL 작성에 초점을 둔다.
