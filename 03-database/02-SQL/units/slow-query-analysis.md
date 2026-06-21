# 느린 쿼리 분석

## 학습 목표

- 느린 쿼리를 latency, row count, lock wait, I/O, plan mismatch 관점으로 분해할 수 있다.
- slow query log, EXPLAIN ANALYZE, query fingerprint, parameter distribution을 활용할 수 있다.
- 백엔드에서 느린 API와 DB 쿼리 병목을 연결해 원인을 좁힐 수 있다.

## 핵심 개념

느린 쿼리는 단순히 실행 시간이 긴 SQL이다. 원인은 다양하다. 인덱스 부재, 잘못된 조건, 과도한 JOIN, 큰 sort, lock wait, stale statistics, 네트워크 전송량, connection pool 대기, 잘못된 pagination이 모두 느린 쿼리처럼 보일 수 있다.

Slow query log는 기준 시간보다 오래 걸린 쿼리를 기록한다. PostgreSQL은 `log_min_duration_statement`로 느린 statement logging을 설정할 수 있고, MySQL은 slow query log를 제공한다. 이 기록은 어떤 SQL fingerprint가 자주 느린지 찾는 출발점이다.

쿼리 fingerprint는 literal 값을 제거하고 같은 형태의 쿼리를 묶은 것이다. `user_id=1`과 `user_id=999999`는 같은 SQL 모양이지만 데이터 분포 때문에 실행 시간이 다를 수 있다. 그래서 대표 parameter와 최악 parameter를 따로 봐야 한다.

## 동작 원리

느린 쿼리 분석은 관측에서 시작한다. API trace에서 DB span이 느린지, DB slow log에 같은 시간대 쿼리가 있는지, connection pool wait가 긴지 확인한다. SQL만 느린 것이 아니라 connection을 얻기 전 대기가 API latency로 보일 수 있다.

실행 계획을 확인할 때는 예상 rows와 실제 rows, scan type, sort, join method, buffer read를 본다. 인덱스를 못 타는지, 너무 많은 row를 읽고 필터링하는지, sort가 disk spill을 만드는지 확인한다.

Lock wait는 실행 계획만으로는 놓칠 수 있다. UPDATE/DELETE가 느리면 row lock, gap lock, transaction 대기, deadlock retry를 확인한다. 같은 SQL이 평소에는 빠른데 특정 시간에만 느리면 lock이나 I/O contention 가능성이 커진다.

## 백엔드 실무 연결

느린 API가 항상 느린 SQL 하나 때문은 아니다. 요청 하나가 작은 쿼리 200개를 실행하는 N+1일 수도 있다. APM에서 query count와 total DB time을 함께 본다.

관리자 검색 화면은 조건 조합이 다양해 특정 parameter에서만 느릴 수 있다. 기간이 1일이면 빠르고 1년이면 느린 쿼리는 default 기간 제한, 비동기 export, read replica, 별도 검색 저장소를 검토한다.

느린 쿼리 수정은 회귀 위험이 있다. 인덱스를 추가하면 읽기는 빨라져도 쓰기가 느려질 수 있고, SQL을 바꾸면 결과 row가 달라질 수 있다. 변경 전후 실행 계획과 결과 건수를 모두 비교한다.

## 예시

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM orders
WHERE DATE(created_at) = DATE '2026-06-16'
ORDER BY created_at DESC;
```

이 쿼리가 느리다면 컬럼 함수 적용으로 인덱스 range scan이 어려운지 확인한다. 다음처럼 반열린 구간으로 바꿔 비교한다.

```sql
WHERE created_at >= TIMESTAMP '2026-06-16'
  AND created_at < TIMESTAMP '2026-06-17'
```

## 흔한 실수

- 느린 API를 보고 SQL 하나만 찾는다.
  ```text
  query count: 301, max query: 20ms, total DB time: 4s
  ```
- 평균 시간만 보고 p95/p99를 놓친다.
  ```text
  avg=30ms, p99=2500ms
  ```
- lock wait를 실행 계획 문제로만 해석한다.
  ```sql
  UPDATE products SET stock = stock - 1 WHERE product_id = ?;
  ```

## 체크 질문

1. 느린 쿼리 분석에서 API trace와 DB slow log를 함께 봐야 하는 이유는 무엇인가?
2. Query fingerprint와 parameter distribution을 함께 봐야 하는 이유는 무엇인가?
3. N+1 문제는 단일 쿼리 시간이 짧아도 왜 API를 느리게 만드는가?
4. Lock wait와 인덱스 부재는 관측상 어떻게 다르게 확인할 수 있는가?

## 요약

느린 쿼리 분석은 SQL 실행 시간뿐 아니라 query count, connection wait, lock wait, I/O, 실행 계획, parameter 분포를 함께 보는 작업이다. Slow query log와 EXPLAIN ANALYZE는 출발점이지만, API trace와 운영 메트릭을 연결해야 실제 병목을 찾을 수 있다.

## 참고 출처

- [PostgreSQL Documentation - Runtime Config Logging](https://www.postgresql.org/docs/current/runtime-config-logging.html): `log_min_duration_statement` 등 느린 statement logging 설정을 반영했다.
- [PostgreSQL Documentation - Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html): 실행 계획과 실제 실행 정보를 느린 쿼리 분석에 활용하는 방식을 반영했다.
- [MySQL 8.4 Reference Manual - The Slow Query Log](https://dev.mysql.com/doc/refman/8.4/en/slow-query-log.html): MySQL slow query log 개념과 활용을 반영했다.

## 자체 검수

이 유닛은 slow query log, query fingerprint, parameter distribution, lock wait, p99, query count, buffer read처럼 느린 쿼리 분석 전용 관측 개념으로 구성했다. 예시도 날짜 함수로 느린 쿼리를 반열린 구간으로 바꾸는 분석 흐름이라 실행 계획 유닛과 구별된다.
