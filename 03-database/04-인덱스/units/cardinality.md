# 카디널리티

## 학습 목표

- 카디널리티가 컬럼 또는 결과 집합에서 서로 다른 값의 개수와 관계됨을 설명할 수 있다.
- high cardinality, low cardinality, distinct count, data distribution을 이해한다.
- 백엔드에서 인덱스 후보 컬럼을 고를 때 카디널리티를 고려할 수 있다.

## 핵심 개념

카디널리티는 문맥에 따라 집합의 원소 수나 컬럼의 distinct value 수를 의미한다. 인덱스 설계에서는 보통 컬럼 값이 얼마나 다양하게 분포하는지를 말한다.

High cardinality 컬럼은 서로 다른 값이 많다. `email`, `user_id`, `order_id`처럼 대부분 고유한 값이 대표적이다. Low cardinality 컬럼은 값 종류가 적다. `gender`, `is_deleted`, `status`처럼 몇 가지 값만 반복된다.

카디널리티가 높으면 equality 조건으로 row를 많이 줄일 수 있어 인덱스 효율이 좋을 가능성이 크다. 카디널리티가 낮은 컬럼은 단독 인덱스로 결과를 충분히 줄이지 못할 수 있다.

하지만 카디널리티만으로 결정하지 않는다. `status='FAILED'`가 전체의 0.1%라면 status 컬럼 자체는 값 종류가 적어도 특정 값의 선택도는 높을 수 있다. 값 분포가 중요하다.

## 동작 원리

DB optimizer는 통계 정보를 이용해 조건이 얼마나 많은 row를 반환할지 추정한다. distinct count와 histogram이 정확할수록 좋은 계획을 고를 가능성이 높다.

통계가 오래되면 optimizer는 실제 분포와 다른 추정을 한다. 대량 insert/delete/update 후 분석 통계가 갱신되지 않으면 인덱스 사용 여부나 JOIN 순서가 나빠질 수 있다.

복합 인덱스에서는 앞쪽 컬럼의 카디널리티와 조건 종류가 중요하다. 하지만 항상 높은 카디널리티 컬럼을 앞에 둔다는 규칙은 위험하다. 쿼리의 equality 조건, range 조건, 정렬 요구를 함께 봐야 한다.

## 백엔드 실무 연결

사용자 이메일 로그인은 high cardinality equality 검색이므로 unique index가 강력하다. 반면 `is_deleted=false`는 대부분 row가 false이면 단독 인덱스 효과가 작다.

주문 상태는 low cardinality지만, `status='FAILED'` 같은 드문 값만 자주 조회하는 운영 화면이라면 partial index 또는 composite index가 도움이 될 수 있다.

테넌트 기반 SaaS에서는 `tenant_id` 단독 카디널리티보다 테넌트별 row 분포가 중요하다. 일부 대형 테넌트에 데이터가 몰리면 평균적인 통계만으로 계획이 흔들릴 수 있다.

## 예시

```sql
SELECT COUNT(DISTINCT email) FROM users;
SELECT status, COUNT(*) FROM orders GROUP BY status;
```

첫 쿼리는 email의 distinct count를 보고, 두 번째 쿼리는 status 값 분포를 확인한다. 인덱스 후보 판단은 이런 실제 분포와 쿼리 빈도를 함께 본다.

## 흔한 실수

- 값 종류가 적은 컬럼에 단독 인덱스를 만들면 항상 도움이 된다고 생각한다.
  ```sql
  CREATE INDEX ix_users_is_deleted ON users(is_deleted);
  ```
- 카디널리티만 보고 복합 인덱스 순서를 정한다.
  ```sql
  -- 실제 쿼리는 tenant_id equality가 항상 있음에도 다른 컬럼을 앞에 둠
  ```
- 데이터 분포가 한쪽으로 치우친 skew를 무시한다.
  ```sql
  SELECT status, COUNT(*) FROM orders GROUP BY status;
  ```

## 체크 질문

1. High cardinality와 low cardinality 컬럼의 예시는 무엇인가?
2. Low cardinality 컬럼도 특정 조건에서 인덱스가 유용할 수 있는 이유는 무엇인가?
3. Optimizer 통계가 오래되면 실행 계획에 어떤 문제가 생길 수 있는가?
4. 복합 인덱스 순서를 카디널리티만으로 정하면 왜 위험한가?

## 요약

카디널리티는 컬럼 값의 다양성과 분포를 이해하는 지표다. High cardinality 컬럼은 equality 검색에 유리한 경우가 많지만, low cardinality 컬럼도 특정 값의 분포와 쿼리 패턴에 따라 인덱스 가치가 있다. 백엔드에서는 distinct count, 값 분포, tenant skew, optimizer 통계를 함께 본다.

## 참고 출처

- [PostgreSQL Documentation - Planner Statistics](https://www.postgresql.org/docs/current/planner-stats.html): distinct value 통계와 row estimate가 실행 계획에 쓰이는 방식을 반영했다.
- [PostgreSQL Documentation - ANALYZE](https://www.postgresql.org/docs/current/sql-analyze.html): 통계 갱신과 planner 사용을 반영했다.
- [MySQL 8.4 Reference Manual - Optimizer Statistics](https://dev.mysql.com/doc/refman/8.4/en/optimizer-statistics.html): MySQL optimizer가 통계와 histogram을 활용하는 배경을 반영했다.

## 자체 검수

이 유닛은 cardinality, distinct count, high/low cardinality, data distribution, skew, planner statistics처럼 카디널리티 전용 개념으로 구성했다. 예시도 컬럼 값 분포 확인 쿼리라 선택도와 인덱스 조건 유닛과 구별된다.
