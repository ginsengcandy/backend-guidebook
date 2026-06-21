# 서브쿼리

## 학습 목표

- 서브쿼리가 SQL 안에 포함된 또 다른 SELECT라는 점을 설명할 수 있다.
- scalar subquery, derived table, correlated subquery, EXISTS, IN의 차이를 이해한다.
- 백엔드에서 조건 필터링, 집계 결과 조인, 존재 여부 확인에 서브쿼리를 안전하게 사용할 수 있다.

## 핵심 개념

서브쿼리는 다른 SQL 문 안에 포함된 SELECT다. WHERE, FROM, SELECT 절 등 여러 위치에서 사용할 수 있다. 복잡한 조건을 단계적으로 표현하거나, 집계 결과를 다시 필터링하는 데 유용하다.

Scalar subquery는 하나의 값을 반환하는 서브쿼리다. SELECT 절이나 WHERE 비교식에서 사용할 수 있다. Derived table은 FROM 절에 있는 서브쿼리로, 결과를 임시 테이블처럼 다룬다.

Correlated subquery는 바깥 쿼리의 컬럼을 참조하는 서브쿼리다. 바깥 행마다 평가될 수 있으므로 데이터가 많을 때 비용이 커질 수 있다. Optimizer가 semi join 등으로 변환할 수도 있지만 항상 가정하면 안 된다.

`EXISTS`는 서브쿼리 결과가 하나라도 있는지 확인한다. 존재 여부만 필요하면 `COUNT(*) > 0`보다 의도가 명확하고, DB가 첫 행을 찾고 멈출 수 있는 계획을 선택할 수 있다.

## 동작 원리

`IN (subquery)`는 바깥 값이 서브쿼리 결과 집합에 포함되는지 확인한다. 단, null이 섞이면 `NOT IN`에서 예상과 다른 결과가 나올 수 있다. `NOT EXISTS`가 더 안전한 경우가 많다.

FROM 절 derived table은 먼저 논리적으로 결과 집합을 만든 뒤 바깥 query가 이를 join/filter한다. 실제 실행에서는 optimizer가 merge하거나 materialize할 수 있다. 복잡한 쿼리를 읽기 쉽게 단계화하는 장점이 있다.

Correlated subquery는 바깥 row의 값을 이용한다. 예를 들어 사용자별 최신 주문을 찾는 쿼리에서 서브쿼리가 `o.user_id = u.user_id`를 참조할 수 있다. 인덱스가 없으면 바깥 row마다 내부 탐색이 반복되어 느려질 수 있다.

## 백엔드 실무 연결

존재 여부 API에서는 `EXISTS`가 자연스럽다. 예를 들어 사용자가 활성 구독을 가지고 있는지만 필요할 때 전체 구독 row를 가져올 필요가 없다.

관리자 목록에서 사용자별 주문 수를 붙일 때는 서브쿼리 집계 derived table을 join할 수 있다. 단, 페이지 대상 사용자만 먼저 좁히고 집계하는지, 전체 주문을 매번 집계하는지에 따라 성능이 크게 달라진다.

ORM query method가 생성한 서브쿼리는 실행 계획을 확인해야 한다. 간단해 보이는 `existsBy...`가 적절한 index를 쓰는지, correlated subquery가 과도하게 반복되지 않는지 확인한다.

## 예시

```sql
SELECT u.user_id, u.email
FROM users u
WHERE EXISTS (
    SELECT 1
    FROM subscriptions s
    WHERE s.user_id = u.user_id
      AND s.status = 'ACTIVE'
);
```

활성 구독이 하나라도 있는 사용자만 반환한다. 존재 여부만 필요하므로 subscription 전체 컬럼을 가져오지 않는다.

## 흔한 실수

- `NOT IN`과 NULL의 상호작용을 놓친다.
  ```sql
  WHERE user_id NOT IN (SELECT user_id FROM banned_users)
  ```
- 존재 여부에 COUNT를 사용해 불필요하게 많이 센다.
  ```sql
  WHERE (SELECT COUNT(*) FROM orders o WHERE o.user_id = u.user_id) > 0
  ```
- correlated subquery 인덱스를 확인하지 않는다.
  ```sql
  WHERE EXISTS (SELECT 1 FROM logs l WHERE l.user_id = u.user_id)
  ```

## 체크 질문

1. Scalar subquery와 derived table은 반환 위치와 형태가 어떻게 다른가?
2. Correlated subquery가 바깥 row마다 반복될 수 있다는 점은 어떤 성능 위험을 만드는가?
3. 존재 여부 확인에서 `EXISTS`가 `COUNT(*) > 0`보다 적합할 수 있는 이유는 무엇인가?
4. `NOT IN`에 null이 섞일 때 왜 결과가 직관과 달라질 수 있는가?

## 요약

서브쿼리는 SQL 안에 포함된 SELECT로, 조건 필터링, 존재 여부 확인, 집계 결과 재사용에 쓰인다. Scalar subquery, derived table, correlated subquery, EXISTS, IN은 목적과 성능 특성이 다르다. 백엔드에서는 실행 계획, null 처리, 인덱스, ORM 생성 쿼리를 함께 확인해야 한다.

## 참고 출처

- [PostgreSQL Documentation - Subquery Expressions](https://www.postgresql.org/docs/current/functions-subquery.html): EXISTS, IN, NOT IN, scalar subquery semantics를 반영했다.
- [PostgreSQL Documentation - Table Expressions](https://www.postgresql.org/docs/current/queries-table-expressions.html): FROM 절 subquery와 derived table 개념을 반영했다.
- [MySQL 8.4 Reference Manual - Subqueries](https://dev.mysql.com/doc/refman/8.4/en/subqueries.html): MySQL의 서브쿼리 종류와 사용 위치 설명을 반영했다.

## 자체 검수

이 유닛은 subquery, scalar subquery, derived table, correlated subquery, EXISTS, IN, NOT IN null issue처럼 서브쿼리 전용 개념으로 구성했다. 예시도 활성 구독 존재 여부 확인이라 JOIN이나 GROUP BY 유닛과 목적이 다르다.
