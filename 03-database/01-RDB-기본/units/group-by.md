# GROUP BY

## 학습 목표

- GROUP BY가 여러 행을 그룹으로 묶고 aggregate function으로 요약한다는 점을 설명할 수 있다.
- COUNT, SUM, AVG, MIN, MAX, HAVING, NULL 처리, grouping key를 이해한다.
- 백엔드에서 통계 API, 관리자 대시보드, 페이지 total count를 정확히 계산할 수 있다.

## 핵심 개념

GROUP BY는 지정한 컬럼 값이 같은 행들을 하나의 그룹으로 묶는다. 그 뒤 `COUNT`, `SUM`, `AVG`, `MIN`, `MAX` 같은 집계 함수가 그룹별 요약값을 계산한다.

Grouping key는 그룹을 나누는 기준이다. `GROUP BY user_id`는 사용자별 그룹을 만들고, `GROUP BY date(created_at), status`는 날짜와 상태 조합별 그룹을 만든다.

HAVING은 그룹이 만들어진 뒤 집계 결과를 필터링한다. WHERE는 그룹화 전에 개별 행을 필터링하고, HAVING은 그룹화 후 집계값을 필터링한다. 이 차이를 모르면 결과가 달라진다.

NULL은 집계에서 주의가 필요하다. `COUNT(*)`는 행 수를 세고, `COUNT(column)`은 null이 아닌 값만 센다. `SUM`이나 `AVG`도 null을 제외하고 계산한다.

## 동작 원리

DB는 WHERE로 대상 행을 먼저 걸러낸 뒤 GROUP BY key별로 행을 모은다. 각 그룹마다 aggregate function을 계산하고, HAVING 조건이 있으면 그룹 단위로 걸러낸다. 마지막으로 ORDER BY/LIMIT이 적용된다.

SELECT 절에는 GROUP BY key 또는 aggregate expression만 둘 수 있다. 그룹 안에 여러 값이 있을 수 있는 일반 컬럼을 그냥 선택하면 어느 값을 보여줘야 할지 모호하다. 일부 DB는 확장 동작을 허용하지만, 이식성과 정확성을 위해 명확히 작성해야 한다.

GROUP BY는 정렬이나 hash aggregation을 사용할 수 있다. 대량 데이터 집계는 메모리와 temp file을 사용할 수 있으므로, 관리자 대시보드 쿼리가 운영 OLTP DB에 부담을 줄 수 있다.

## 백엔드 실무 연결

일별 주문 수 API는 `GROUP BY date(created_at)`로 쉽게 만들 수 있지만, timezone 기준을 명확히 해야 한다. UTC 날짜와 한국 날짜가 다르면 일별 매출이 달라진다.

페이지 total count는 JOIN과 함께 쓰면 중복이 생길 수 있다. 주문과 주문 라인을 JOIN한 뒤 `COUNT(*)`를 하면 주문 수가 아니라 주문 라인 수를 셀 수 있다. `COUNT(DISTINCT o.order_id)`가 필요한지 확인한다.

대시보드 집계는 실시간성이 필요 없는 경우 materialized view나 배치 집계 테이블로 분리한다. 매 요청마다 큰 테이블을 GROUP BY하면 API 서버보다 DB가 먼저 병목이 된다.

## 예시

```sql
SELECT status, COUNT(*) AS order_count, SUM(total_amount) AS total_sales
FROM orders
WHERE created_at >= TIMESTAMP '2026-06-01'
GROUP BY status
HAVING COUNT(*) >= 10
ORDER BY total_sales DESC;
```

6월 이후 주문을 상태별로 묶고, 주문 수가 10건 이상인 상태만 보여준다. WHERE는 그룹 전, HAVING은 그룹 후에 적용된다.

## 흔한 실수

- WHERE와 HAVING을 혼동한다.
  ```sql
  WHERE COUNT(*) > 10
  ```
- JOIN 후 중복 row를 count한다.
  ```sql
  SELECT COUNT(*) FROM orders o JOIN order_lines l ON l.order_id = o.order_id;
  ```
- timezone 없이 날짜별 집계를 한다.
  ```sql
  GROUP BY DATE(created_at) -- DB/session timezone 의존 가능
  ```

## 체크 질문

1. WHERE와 HAVING은 SQL 실행 흐름에서 어느 시점에 적용되는가?
2. `COUNT(*)`와 `COUNT(column)`은 null 처리에서 어떻게 다른가?
3. JOIN 후 주문 수를 셀 때 `COUNT(*)`가 틀릴 수 있는 이유는 무엇인가?
4. 일별 매출 집계에서 timezone을 명확히 해야 하는 이유는 무엇인가?

## 요약

GROUP BY는 행을 grouping key별로 묶고 aggregate function으로 요약한다. WHERE는 그룹화 전 행 필터, HAVING은 그룹화 후 그룹 필터다. 백엔드에서는 통계 API, 관리자 대시보드, total count에서 null, 중복 row, timezone, 대량 집계 비용을 주의해야 한다.

## 참고 출처

- [PostgreSQL Documentation - GROUP BY and HAVING](https://www.postgresql.org/docs/current/queries-table-expressions.html#QUERIES-GROUP): GROUP BY와 HAVING의 query semantics를 반영했다.
- [PostgreSQL Documentation - Aggregate Functions](https://www.postgresql.org/docs/current/functions-aggregate.html): COUNT, SUM, AVG 등 aggregate function과 null 처리 설명을 반영했다.
- [MySQL 8.4 Reference Manual - GROUP BY Handling](https://dev.mysql.com/doc/refman/8.4/en/group-by-handling.html): GROUP BY에서 nonaggregated column 처리와 SQL mode 관련 주의점을 반영했다.

## 자체 검수

이 유닛은 GROUP BY, aggregate function, COUNT, SUM, HAVING, grouping key, null aggregation처럼 그룹 집계 전용 용어로 구성했다. 예시도 상태별 주문 수와 매출 집계라 JOIN이나 트랜잭션 유닛과 다르다.
