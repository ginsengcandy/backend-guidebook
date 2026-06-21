# 실행 계획 확인

## 학습 목표

- EXPLAIN과 EXPLAIN ANALYZE가 쿼리 실행 계획과 실제 실행 정보를 보여준다는 점을 설명할 수 있다.
- sequential scan, index scan, nested loop, hash join, sort, estimated rows, actual rows를 읽을 수 있다.
- 백엔드에서 쿼리 변경 전후 성능을 실행 계획으로 비교할 수 있다.

## 핵심 개념

실행 계획은 DB optimizer가 SQL을 어떤 방식으로 실행할지 결정한 계획이다. 같은 결과를 내는 SQL도 테이블 접근 순서, 인덱스 사용 여부, JOIN 알고리즘, 정렬 방식에 따라 성능이 크게 달라진다.

EXPLAIN은 실제로 쿼리를 실행하지 않고 planner가 선택한 계획을 보여준다. EXPLAIN ANALYZE는 쿼리를 실제 실행하고 실제 시간, 실제 row 수를 함께 보여준다. 쓰기 쿼리에 EXPLAIN ANALYZE를 쓰면 실제 변경이 발생할 수 있으므로 transaction rollback 등 안전장치가 필요하다.

Sequential scan은 테이블을 순차적으로 읽는다. Index scan은 인덱스를 통해 필요한 row를 찾는다. Sort는 정렬 작업이고, Nested Loop/Hash Join/Merge Join은 JOIN 구현 방식이다.

Estimated rows와 actual rows 차이는 통계 문제를 알려준다. 예상은 10행인데 실제는 100만 행이면 optimizer가 잘못된 비용 판단을 했을 수 있다. 통계 갱신, 조건식 수정, 인덱스 조정이 필요할 수 있다.

## 동작 원리

Optimizer는 테이블 통계, 인덱스 통계, 조건 selectivity, 비용 파라미터를 바탕으로 여러 계획 중 비용이 낮은 것을 고른다. SQL 작성 순서와 실제 실행 계획은 다를 수 있다.

EXPLAIN 출력은 tree 형태다. 아래 node가 먼저 row를 만들고 위 node가 그 결과를 소비한다. 예를 들어 index scan node가 orders row를 만들고, 그 결과를 nested loop join이 users와 결합할 수 있다.

EXPLAIN ANALYZE는 실제 실행을 포함하므로 cache 상태, 동시 부하, parameter 값에 따라 결과가 달라질 수 있다. 한 번의 결과만 보고 단정하지 말고 대표 parameter와 운영 데이터 분포를 고려한다.

## 백엔드 실무 연결

쿼리를 최적화할 때는 "인덱스를 추가했다"에서 끝내지 않고 계획이 바뀌었는지 확인한다. sequential scan에서 index scan으로 바뀌었는지, sort가 사라졌는지, actual time이 줄었는지 본다.

ORM이 생성한 SQL도 실행 계획을 봐야 한다. Repository method 이름이 간단해 보여도 실제 SQL은 JOIN, subquery, distinct, order by를 포함할 수 있다.

운영 DB에서 EXPLAIN ANALYZE를 무심코 실행하면 비싼 쿼리를 실제로 돌리는 것이다. 읽기 부하가 큰 쿼리는 read replica나 staging with production-like data에서 먼저 확인한다.

## 예시

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT order_id, created_at
FROM orders
WHERE user_id = 10
ORDER BY created_at DESC
LIMIT 20;
```

`ANALYZE`는 실제 실행 시간과 row 수를 보여주고, `BUFFERS`는 shared buffer hit/read 정보를 보여준다. 인덱스가 맞으면 user_id와 created_at 정렬을 활용하는 계획을 기대할 수 있다.

## 흔한 실수

- EXPLAIN만 보고 실제 실행 시간이 줄었다고 단정한다.
  ```sql
  EXPLAIN SELECT ...; -- 실제 실행 정보 없음
  ```
- 쓰기 쿼리에 EXPLAIN ANALYZE를 안전장치 없이 실행한다.
  ```sql
  EXPLAIN ANALYZE UPDATE orders SET status = 'CANCELED';
  ```
- estimated rows와 actual rows 차이를 무시한다.
  ```text
  rows=10 estimated, actual rows=500000
  ```

## 체크 질문

1. EXPLAIN과 EXPLAIN ANALYZE의 가장 중요한 차이는 무엇인가?
2. Sequential scan이 항상 나쁜 계획이 아닌 이유는 무엇인가?
3. Estimated rows와 actual rows 차이가 크면 무엇을 의심해야 하는가?
4. ORM 쿼리도 실행 계획을 확인해야 하는 이유는 무엇인가?

## 요약

실행 계획은 DB가 SQL을 어떻게 실행할지 보여주는 지도다. EXPLAIN은 계획을, EXPLAIN ANALYZE는 실제 실행 정보까지 보여준다. 백엔드에서는 인덱스 사용 여부, JOIN 방식, sort, row 추정 오차, buffer read를 확인해 쿼리 최적화의 근거로 삼아야 한다.

## 참고 출처

- [PostgreSQL Documentation - Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html): EXPLAIN/EXPLAIN ANALYZE, plan node, estimated/actual rows 설명을 반영했다.
- [PostgreSQL Documentation - EXPLAIN](https://www.postgresql.org/docs/current/sql-explain.html): EXPLAIN 옵션과 ANALYZE/BUFFERS 동작을 반영했다.
- [MySQL 8.4 Reference Manual - EXPLAIN Statement](https://dev.mysql.com/doc/refman/8.4/en/explain.html): MySQL의 EXPLAIN 기반 실행 계획 확인 방식을 반영했다.

## 자체 검수

이 유닛은 EXPLAIN, EXPLAIN ANALYZE, sequential scan, index scan, nested loop, hash join, estimated rows, actual rows처럼 실행 계획 확인 전용 용어로 구성했다. 예시도 `EXPLAIN (ANALYZE, BUFFERS)`라 느린 쿼리 분석 유닛보다 계획 읽기 자체에 집중한다.
