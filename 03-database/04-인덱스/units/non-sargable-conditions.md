# 인덱스가 안 타는 조건

## 학습 목표

- 인덱스가 있어도 조건식 형태 때문에 optimizer가 활용하기 어려운 경우를 설명할 수 있다.
- 함수 적용, 암시적 형변환, leading wildcard, OR 조건, 낮은 선택도 문제를 구분할 수 있다.
- 백엔드 검색 쿼리를 sargable하게 바꿀 수 있다.

## 핵심 개념

인덱스가 안 탄다는 말은 인덱스가 존재하지만 실행 계획에서 선택되지 않거나, 선택되어도 기대만큼 범위를 줄이지 못한다는 뜻이다. 인덱스 유무가 아니라 쿼리 조건식과 데이터 분포가 함께 문제다.

Sargable 조건은 인덱스 탐색에 적합한 조건이다. `created_at >= ? AND created_at < ?`는 sargable하지만, `DATE(created_at) = ?`는 컬럼에 함수를 적용해 일반 B-Tree 인덱스를 사용하기 어렵게 만든다.

암시적 형변환도 문제다. 컬럼은 숫자인데 문자열 parameter와 비교하거나, 컬럼 collation/function을 바꾸면 DB가 컬럼 값을 변환해 비교할 수 있다. 이 경우 인덱스 key 순서를 그대로 활용하기 어렵다.

Leading wildcard LIKE인 `%keyword`나 `%keyword%`는 B-Tree의 앞쪽 정렬을 활용하지 못한다. Prefix 검색 `keyword%`와 substring 검색은 다른 문제다.

## 동작 원리

B-Tree 인덱스는 정렬된 key에서 시작 지점을 찾는다. 컬럼 값을 함수로 감싸면 인덱스에 저장된 원래 key와 조건의 비교식이 맞지 않는다. 함수 기반 인덱스를 만들지 않는 한 DB는 row마다 함수를 계산해야 할 수 있다.

OR 조건은 여러 인덱스를 조합해야 하거나 큰 범위를 읽게 만들 수 있다. DB가 bitmap OR 같은 계획을 선택할 수도 있지만, 복잡한 optional 조건에서는 union으로 나누는 것이 더 명확할 때가 있다.

통계상 대부분 row를 반환하는 조건은 인덱스를 타지 않는 것이 정상일 수 있다. optimizer가 sequential scan을 고른 것은 "인덱스를 못 씀"이 아니라 "인덱스가 더 비쌈"일 수 있다.

## 백엔드 실무 연결

일별 검색에서 `DATE(created_at)`를 자주 쓰면 API가 느려질 수 있다. request에서 시작/끝 timestamp를 계산해 반열린 구간으로 전달한다.

대소문자 무시 이메일 검색은 `LOWER(email) = LOWER(?)`보다 저장 시 normalized_email 컬럼을 두거나 함수 기반 인덱스를 검토한다.

관리자 검색에서 이름 substring 검색이 필요하면 일반 B-Tree가 아니라 full-text search, trigram index, 별도 검색 엔진을 고려한다.

## 예시

```sql
-- 좋지 않은 형태
WHERE DATE(created_at) = DATE '2026-06-16'

-- 인덱스 친화적 형태
WHERE created_at >= TIMESTAMP '2026-06-16'
  AND created_at < TIMESTAMP '2026-06-17'
```

컬럼에 함수를 적용하지 않고 범위 조건으로 바꾸면 created_at B-Tree 인덱스를 활용하기 쉬워진다.

## 흔한 실수

- 컬럼을 함수로 감싼다.
  ```sql
  WHERE LOWER(email) = 'a@example.com'
  ```
- 숫자 컬럼에 문자열 parameter를 넘긴다.
  ```sql
  WHERE user_id = '123'
  ```
- substring 검색을 B-Tree 인덱스로 해결하려 한다.
  ```sql
  WHERE name LIKE '%kim%'
  ```

## 체크 질문

1. Sargable 조건은 어떤 조건을 의미하는가?
2. 컬럼에 함수를 적용하면 B-Tree 인덱스 활용이 어려운 이유는 무엇인가?
3. Leading wildcard LIKE가 prefix LIKE와 다른 이유는 무엇인가?
4. Sequential scan이 선택되었다고 항상 나쁜 계획이 아닌 이유는 무엇인가?

## 요약

인덱스가 있어도 조건식이 sargable하지 않거나 선택도가 낮으면 optimizer가 인덱스를 선택하지 않을 수 있다. 함수 적용, 암시적 cast, leading wildcard, 복잡한 OR 조건은 대표적인 원인이다. 백엔드에서는 입력을 정규화하고, 반열린 범위 조건과 적절한 검색 인덱스를 사용해야 한다.

## 참고 출처

- [PostgreSQL Documentation - Indexes](https://www.postgresql.org/docs/current/indexes.html): 인덱스가 특정 query condition에서 사용되는 방식과 planner 선택을 반영했다.
- [PostgreSQL Documentation - Indexes on Expressions](https://www.postgresql.org/docs/current/indexes-expressional.html): 함수 기반 조건에는 expression index가 필요할 수 있음을 반영했다.
- [MySQL 8.4 Reference Manual - How MySQL Uses Indexes](https://dev.mysql.com/doc/refman/8.4/en/mysql-indexes.html): MySQL의 인덱스 사용 조건과 LIKE prefix 활용을 반영했다.

## 자체 검수

이 유닛은 non-sargable, function on column, implicit cast, leading wildcard, expression index, sequential scan 선택처럼 인덱스 미사용 조건 전용 개념으로 구성했다. 예시도 `DATE(created_at)`를 범위 조건으로 바꾸는 내용이라 ORDER BY나 LIKE 전용 유닛과 구분된다.
