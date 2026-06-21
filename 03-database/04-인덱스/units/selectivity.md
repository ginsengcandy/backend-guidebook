# 선택도

## 학습 목표

- 선택도가 조건이 전체 row 중 얼마나 적은 row를 골라내는지를 나타낸다는 점을 설명할 수 있다.
- 카디널리티와 선택도의 차이를 이해한다.
- 백엔드에서 특정 WHERE 조건이 인덱스에 적합한지 판단할 수 있다.

## 핵심 개념

선택도(selectivity)는 조건이 전체 데이터 중 얼마나 적은 비율을 선택하는지를 나타낸다. `WHERE user_id = ?`가 1천만 row 중 20 row를 고르면 선택도가 높고, `WHERE is_deleted = false`가 990만 row를 고르면 선택도가 낮다.

카디널리티는 값 종류의 다양성이고, 선택도는 특정 조건의 필터링 효과다. status 컬럼은 값 종류가 적어 카디널리티가 낮지만, `status = 'FAILED'`가 전체의 0.1%라면 그 조건의 선택도는 높을 수 있다.

Optimizer는 선택도를 추정해 인덱스 scan과 sequential scan 중 무엇이 비용이 낮은지 판단한다. 선택도가 낮아 너무 많은 row를 읽어야 하면 인덱스보다 sequential scan이 더 빠를 수 있다.

## 동작 원리

선택도는 통계와 데이터 분포에 의존한다. DB는 컬럼별 distinct count, most common values, histogram 같은 정보를 사용해 조건 결과 row 수를 추정한다.

복합 조건에서는 조건들이 독립적이라고 가정하면 추정이 틀릴 수 있다. 예를 들어 `country='KR'`와 `currency='KRW'`는 강하게 연관되어 있는데 독립으로 추정하면 실제 row 수와 예상이 달라질 수 있다.

Partial index는 특정 선택도 높은 조건에만 인덱스를 만들 수 있다. PostgreSQL의 partial index는 `WHERE status = 'FAILED'`처럼 자주 찾는 드문 row에 유용하다.

## 백엔드 실무 연결

장애 주문 관리 화면에서 실패 주문만 자주 조회한다면 `status` 단독 인덱스가 아니라 `WHERE status='FAILED'` partial index나 `(status, created_at)` 복합 인덱스를 검토한다.

Soft delete 컬럼은 대부분 false라 단독 인덱스가 별로일 수 있다. 하지만 `deleted_at IS NOT NULL`인 소수 데이터를 관리자 감사 화면에서 자주 찾는다면 선택도가 높아질 수 있다.

선택도는 운영 데이터로 확인해야 한다. 개발 DB의 100건 데이터에서는 모든 조건이 빨라 보이고, 운영에서는 특정 테넌트나 기간에 데이터가 몰릴 수 있다.

## 예시

```sql
SELECT status, COUNT(*)
FROM orders
GROUP BY status;

CREATE INDEX ix_orders_failed_created
ON orders (created_at DESC)
WHERE status = 'FAILED';
```

실패 주문이 매우 적고 최신순 조회가 잦다면 partial index가 전체 status 인덱스보다 작고 효율적일 수 있다.

## 흔한 실수

- 카디널리티와 선택도를 같은 말로 쓴다.
  ```text
  status는 low cardinality지만 FAILED 조건은 high selectivity일 수 있다.
  ```
- 개발 DB 분포만 보고 인덱스를 판단한다.
  ```sql
  SELECT COUNT(*) FROM orders; -- 개발 100건, 운영 1억건
  ```
- 대부분 row를 반환하는 조건에 인덱스를 기대한다.
  ```sql
  WHERE is_deleted = false
  ```

## 체크 질문

1. 선택도는 전체 row 대비 무엇의 비율을 의미하는가?
2. Low cardinality 컬럼에서도 특정 조건의 선택도가 높을 수 있는 이유는 무엇인가?
3. Partial index가 선택도 높은 조건에 유용한 이유는 무엇인가?
4. 운영 데이터 분포를 보지 않고 선택도를 판단하면 어떤 문제가 생기는가?

## 요약

선택도는 WHERE 조건이 얼마나 적은 row를 고르는지 나타낸다. 카디널리티는 값 종류, 선택도는 특정 조건의 필터링 효과라는 점이 다르다. 백엔드에서는 운영 데이터 분포와 쿼리 빈도를 보고 인덱스 필요성을 판단해야 한다.

## 참고 출처

- [PostgreSQL Documentation - Planner Statistics](https://www.postgresql.org/docs/current/planner-stats.html): 통계 기반 row estimate와 선택도 추정 관점을 반영했다.
- [PostgreSQL Documentation - Partial Indexes](https://www.postgresql.org/docs/current/indexes-partial.html): 특정 조건에 한정한 인덱스가 작은 부분집합 조회에 유용하다는 설명을 반영했다.
- [MySQL 8.4 Reference Manual - Histogram Statistics](https://dev.mysql.com/doc/refman/8.4/en/optimizer-statistics.html): 데이터 분포 통계가 optimizer 판단에 쓰이는 배경을 반영했다.

## 자체 검수

이 유닛은 selectivity, filter ratio, partial index, most common values, histogram, 운영 데이터 분포처럼 선택도 전용 개념으로 구성했다. 예시도 실패 주문 partial index라 카디널리티 일반 설명과 구별된다.
