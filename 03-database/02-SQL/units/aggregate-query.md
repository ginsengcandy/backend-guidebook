# 집계 쿼리

## 학습 목표

- COUNT, SUM, AVG, MIN, MAX와 GROUP BY/HAVING을 사용해 집계 쿼리를 작성할 수 있다.
- NULL, DISTINCT, JOIN 중복, timezone이 집계 결과에 미치는 영향을 이해한다.
- 백엔드 통계 API와 관리자 대시보드에서 정확한 집계 기준을 정의할 수 있다.

## 핵심 개념

집계 쿼리는 여러 행을 하나의 요약값이나 그룹별 요약값으로 바꾸는 SQL이다. `COUNT(*)`는 행 수, `SUM(amount)`는 합계, `AVG(score)`는 평균, `MIN/MAX`는 최소/최대값을 계산한다.

GROUP BY는 집계 기준을 만든다. `GROUP BY status`는 상태별 집계를 만들고, `GROUP BY user_id, status`는 사용자와 상태 조합별 집계를 만든다. HAVING은 집계 결과를 기준으로 그룹을 필터링한다.

NULL 처리는 집계 정확성에 중요하다. `COUNT(*)`는 null 여부와 관계없이 행을 세지만, `COUNT(column)`은 null이 아닌 값만 센다. `SUM`과 `AVG`도 null을 제외한다.

DISTINCT는 중복 제거 후 집계한다. JOIN 결과에서 부모 row가 반복될 때 `COUNT(DISTINCT orders.order_id)`가 필요할 수 있다. 하지만 DISTINCT는 비용이 크므로 중복이 왜 생기는지 먼저 이해해야 한다.

## 동작 원리

DB는 WHERE 조건으로 행을 먼저 줄이고, GROUP BY key로 그룹을 만든 뒤 aggregate function을 적용한다. HAVING 조건은 그 뒤 그룹 단위로 평가된다. ORDER BY는 최종 집계 결과를 정렬한다.

대량 집계는 CPU, 메모리, temp file을 많이 쓸 수 있다. Hash aggregate는 group key를 hash table에 담고, sort aggregate는 정렬 후 묶는다. group key cardinality가 높으면 메모리 사용량이 커진다.

시간별 집계는 timestamp 변환을 포함한다. `DATE(created_at)`는 DB/session timezone에 따라 의미가 달라질 수 있고, 컬럼에 함수를 적용해 인덱스 활용을 방해할 수도 있다.

## 백엔드 실무 연결

일별 매출은 "어느 timezone의 하루인가"를 먼저 정해야 한다. 한국 서비스라면 UTC 저장 timestamp를 Asia/Seoul 기준 날짜로 변환해 집계해야 운영자 화면과 정산 기준이 맞다.

관리자 대시보드에서 매 요청마다 주문 전체를 GROUP BY하면 운영 DB 부하가 커진다. 일정 주기 배치 집계, materialized view, read replica, OLAP 저장소를 검토한다.

JOIN 후 count는 자주 틀린다. 주문 수를 세려는데 주문 라인을 join하면 주문 라인 수를 세게 된다. 통계 API는 "무엇을 한 건으로 볼 것인가"를 명확히 정의해야 한다.

## 예시

```sql
SELECT
    status,
    COUNT(*) AS order_count,
    SUM(total_amount) AS sales_amount,
    AVG(total_amount) AS average_order_amount
FROM orders
WHERE created_at >= TIMESTAMP '2026-06-01'
  AND created_at < TIMESTAMP '2026-07-01'
GROUP BY status
HAVING COUNT(*) >= 10
ORDER BY sales_amount DESC;
```

6월 주문을 상태별로 집계하고, 주문 수가 10건 이상인 상태만 반환한다.

## 흔한 실수

- COUNT 컬럼과 COUNT 별표 차이를 모른다.
  ```sql
  SELECT COUNT(paid_at) FROM orders; -- 미결제 주문 제외
  ```
- JOIN 중복을 무시하고 센다.
  ```sql
  SELECT COUNT(*) FROM orders o JOIN order_lines l ON l.order_id = o.order_id;
  ```
- 날짜 컬럼에 함수를 적용해 인덱스 활용을 어렵게 만든다.
  ```sql
  WHERE DATE(created_at) = DATE '2026-06-16'
  ```

## 체크 질문

1. `COUNT(*)`와 `COUNT(paid_at)`은 어떤 결과 차이를 만들 수 있는가?
2. HAVING은 WHERE와 달리 어떤 값을 기준으로 필터링하는가?
3. JOIN 후 `COUNT(DISTINCT ...)`가 필요한 상황은 언제인가?
4. 일별 집계에서 timezone과 인덱스를 함께 고려해야 하는 이유는 무엇인가?

## 요약

집계 쿼리는 여러 행을 요약해 통계와 대시보드 데이터를 만든다. GROUP BY, HAVING, aggregate function, NULL, DISTINCT, JOIN 중복이 정확성을 좌우한다. 백엔드에서는 집계 기준, timezone, 대량 집계 부하, 사전 집계 전략을 명확히 정해야 한다.

## 참고 출처

- [PostgreSQL Documentation - Aggregate Functions](https://www.postgresql.org/docs/current/functions-aggregate.html): COUNT/SUM/AVG 등 aggregate function과 null 처리 설명을 반영했다.
- [PostgreSQL Documentation - GROUP BY](https://www.postgresql.org/docs/current/queries-table-expressions.html#QUERIES-GROUP): GROUP BY/HAVING 처리 의미를 반영했다.
- [MySQL 8.4 Reference Manual - Aggregate Functions](https://dev.mysql.com/doc/refman/8.4/en/aggregate-functions.html): MySQL aggregate function의 동작과 DISTINCT 사용을 반영했다.

## 자체 검수

이 유닛은 aggregate query, COUNT, SUM, AVG, GROUP BY, HAVING, DISTINCT, timezone aggregation처럼 집계 SQL 전용 개념으로 구성했다. 예시도 상태별 주문 매출 통계라 CRUD나 조건 검색 유닛과 구별된다.
