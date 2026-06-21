# 인덱스를 고려한 쿼리

## 학습 목표

- 쿼리 조건과 정렬이 인덱스 컬럼 순서와 어떻게 맞아야 하는지 설명할 수 있다.
- sargable predicate, function on column, implicit cast, covering index를 이해한다.
- 백엔드에서 인덱스를 만들었는데도 느린 쿼리의 작성 패턴을 수정할 수 있다.

## 핵심 개념

인덱스를 고려한 쿼리는 DB가 인덱스를 효과적으로 사용할 수 있도록 WHERE, JOIN, ORDER BY 조건을 작성하는 것이다. 인덱스가 존재하는 것과 optimizer가 그 인덱스를 선택하는 것은 다르다.

Sargable predicate는 인덱스 탐색에 적합한 조건을 말한다. `created_at >= ? AND created_at < ?`는 범위 탐색에 적합하지만, `DATE(created_at) = ?`는 컬럼에 함수를 적용해 일반 인덱스 사용을 어렵게 만들 수 있다.

복합 인덱스는 equality 조건, range 조건, ordering을 함께 고려한다. `(user_id, created_at DESC, order_id DESC)` 인덱스는 특정 user의 최신 주문 페이징에 잘 맞는다.

Covering index는 쿼리에 필요한 컬럼을 인덱스만으로 충족할 수 있는 경우다. 테이블 row를 추가로 읽지 않아도 되므로 빠를 수 있지만, 인덱스가 커지고 쓰기 비용이 증가한다.

## 동작 원리

DB optimizer는 통계와 비용 모델로 index scan, sequential scan, bitmap scan 등을 선택한다. 결과가 테이블의 큰 비율이면 index scan보다 sequential scan이 더 효율적일 수 있다.

컬럼 타입과 parameter 타입이 다르면 암시적 cast가 생길 수 있다. 이 cast가 컬럼 쪽에 적용되면 인덱스 활용이 어려워질 수 있다. 예를 들어 숫자 컬럼을 문자열 파라미터와 비교하는 코드는 드라이버/DB별로 계획 문제가 생길 수 있다.

OR 조건은 인덱스 활용을 어렵게 만들 수 있다. 서로 다른 컬럼의 OR가 많으면 union으로 쿼리를 나누거나 검색 전용 인덱스/엔진을 검토할 수 있다.

## 백엔드 실무 연결

주문 목록 API는 쿼리와 인덱스를 같이 설계해야 한다. `WHERE user_id = ? ORDER BY created_at DESC, order_id DESC LIMIT 20`이면 인덱스도 그 접근 패턴을 반영해야 한다.

검색 조건을 자유롭게 조합하는 관리자 화면은 단일 복합 인덱스로 모두 해결하기 어렵다. 자주 쓰는 조건 조합을 로그로 확인하고, 나머지는 느려도 되는 관리 기능인지 분리한다.

ORM이 생성한 쿼리가 인덱스를 못 타는 경우가 있다. lower 함수, cast, fetch join, nullable 조건, OR 조합이 들어갔는지 SQL 로그와 실행 계획을 확인한다.

## 예시

```sql
-- 인덱스 친화적
WHERE created_at >= TIMESTAMP '2026-06-16'
  AND created_at < TIMESTAMP '2026-06-17'

-- 인덱스 활용이 어려울 수 있음
WHERE DATE(created_at) = DATE '2026-06-16'
```

두 쿼리는 같은 하루를 찾는 것처럼 보이지만, 두 번째는 컬럼에 함수를 적용한다. 함수 기반 인덱스가 없다면 일반 created_at 인덱스를 활용하기 어렵다.

## 흔한 실수

- 인덱스 컬럼에 함수를 적용한다.
  ```sql
  WHERE LOWER(email) = LOWER(:email)
  ```
- LIKE 앞에 wildcard를 붙인다.
  ```sql
  WHERE name LIKE '%kim%'
  ```
- 복합 인덱스와 다른 정렬을 요구한다.
  ```sql
  CREATE INDEX ix ON orders(user_id, created_at DESC);
  ORDER BY created_at ASC
  ```

## 체크 질문

1. Sargable predicate란 무엇인가?
2. 컬럼에 함수를 적용하면 일반 인덱스 사용이 어려워질 수 있는 이유는 무엇인가?
3. Covering index는 읽기 성능과 쓰기 비용에 어떤 trade-off를 만드는가?
4. 관리자 검색처럼 조건 조합이 많은 화면은 인덱스를 어떻게 우선순위화해야 하는가?

## 요약

인덱스를 고려한 쿼리는 WHERE/JOIN/ORDER BY가 인덱스 구조와 잘 맞도록 작성하는 것이다. 함수 적용, 암시적 cast, leading wildcard, OR 남용은 인덱스 활용을 방해할 수 있다. 백엔드에서는 실제 쿼리 패턴과 실행 계획을 보고 인덱스와 SQL을 함께 조정해야 한다.

## 참고 출처

- [PostgreSQL Documentation - Indexes](https://www.postgresql.org/docs/current/indexes.html): 인덱스 사용 목적과 planner 선택을 반영했다.
- [PostgreSQL Documentation - Indexes and ORDER BY](https://www.postgresql.org/docs/current/indexes-ordering.html): 인덱스가 ORDER BY를 지원하는 방식과 정렬 방향을 반영했다.
- [MySQL 8.4 Reference Manual - How MySQL Uses Indexes](https://dev.mysql.com/doc/refman/8.4/en/mysql-indexes.html): MySQL의 index 사용 방식과 query condition 고려를 반영했다.

## 자체 검수

이 유닛은 sargable predicate, function on column, implicit cast, covering index, composite index ordering, leading wildcard처럼 인덱스를 고려한 SQL 작성 전용 개념으로 구성했다. 예시도 날짜 조건을 인덱스 친화적으로 바꾸는 내용이라 일반 인덱스 설명과 다르다.
