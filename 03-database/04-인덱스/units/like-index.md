# LIKE 검색과 인덱스

## 학습 목표

- LIKE 패턴에서 prefix 검색과 substring 검색이 인덱스 활용 관점에서 다르다는 점을 설명할 수 있다.
- `%keyword%`, `keyword%`, collation, case-insensitive search, full-text/trigram index를 구분할 수 있다.
- 백엔드 검색 API에서 일반 B-Tree와 검색 전용 인덱스의 경계를 판단할 수 있다.

## 핵심 개념

LIKE는 문자열 패턴 매칭 연산이다. `%`는 임의 길이 문자열, `_`는 한 글자를 의미한다. `name LIKE 'kim%'`는 prefix 검색이고, `name LIKE '%kim%'`는 substring 검색이다.

B-Tree 인덱스는 앞에서부터 정렬된 key를 찾는 데 강하다. 따라서 prefix 검색은 조건과 collation이 맞으면 인덱스 활용 가능성이 있지만, leading wildcard가 있는 `%kim%`는 시작 지점을 찾기 어렵다.

대소문자 무시 검색은 DB별 collation, `LOWER()` 함수, citext, generated column, expression index 같은 선택지가 있다. `LOWER(name) LIKE 'kim%'`는 함수 기반 인덱스가 없으면 일반 name 인덱스를 활용하기 어렵다.

Substring 검색, 형태소 검색, 랭킹 검색은 일반 B-Tree보다 full-text search, trigram index, Elasticsearch/OpenSearch 같은 검색 엔진이 더 적합할 수 있다.

## 동작 원리

`LIKE 'abc%'`는 정렬된 인덱스에서 `abc`로 시작하는 범위를 찾는 문제로 바꿀 수 있다. 하지만 locale collation과 pattern operator class에 따라 DB가 인덱스를 사용할 수 있는 조건이 다르다.

`LIKE '%abc%'`는 문자열 중간 어디에 abc가 있을지 모르므로 B-Tree의 왼쪽부터 정렬된 구조를 활용하기 어렵다. DB는 많은 row를 검사해야 할 수 있다.

사용자 입력을 LIKE 패턴으로 만들 때 `%`와 `_` escape가 필요하다. 사용자가 `_`를 검색했는데 wildcard로 해석되면 결과가 달라진다. SQL injection 방지를 위해 pattern도 bind parameter로 넘긴다.

## 백엔드 실무 연결

관리자 화면에서 이메일 prefix 검색은 B-Tree로 충분할 수 있다. `WHERE email LIKE 'abc%'`와 email index가 잘 맞는다.

상품명 substring 검색, 오타 허용, 정렬 랭킹이 필요하면 DB LIKE만으로는 한계가 크다. PostgreSQL trigram index나 full-text search, 별도 검색 엔진을 검토한다.

검색어 정규화도 중요하다. 저장 시 lower-case normalized column을 두면 매 요청 `LOWER(column)`을 피하고 인덱스 친화적인 조건을 만들 수 있다.

## 예시

```sql
-- prefix 검색
SELECT user_id, email
FROM users
WHERE email LIKE 'kim%'
ORDER BY email
LIMIT 20;

-- substring 검색: 일반 B-Tree로는 비효율적일 수 있음
SELECT product_id, name
FROM products
WHERE name LIKE '%keyboard%';
```

두 LIKE는 같은 문자열 검색처럼 보이지만 인덱스 활용 가능성이 크게 다르다.

## 흔한 실수

- 모든 LIKE 검색이 인덱스를 탄다고 생각한다.
  ```sql
  WHERE name LIKE '%kim%'
  ```
- 대소문자 무시 검색에 매번 함수를 적용한다.
  ```sql
  WHERE LOWER(email) LIKE LOWER(:keyword) || '%'
  ```
- 사용자 입력의 wildcard를 escape하지 않는다.
  ```java
  String pattern = "%" + keyword + "%"; // keyword에 %나 _ 포함 가능
  ```

## 체크 질문

1. Prefix LIKE와 leading wildcard LIKE는 B-Tree 관점에서 어떻게 다른가?
2. `LOWER(column)` 조건이 일반 인덱스 활용을 어렵게 만드는 이유는 무엇인가?
3. 사용자가 입력한 `%`와 `_`를 escape해야 하는 이유는 무엇인가?
4. 상품명 검색에서 full-text/trigram/search engine을 고려해야 하는 요구사항은 무엇인가?

## 요약

LIKE 검색은 패턴 형태에 따라 인덱스 활용 가능성이 달라진다. Prefix 검색은 B-Tree와 맞을 수 있지만, `%keyword%` substring 검색은 일반 인덱스로 어렵다. 백엔드에서는 case normalization, wildcard escape, 검색 전용 인덱스 또는 검색 엔진 도입 기준을 명확히 해야 한다.

## 참고 출처

- [PostgreSQL Documentation - Pattern Matching](https://www.postgresql.org/docs/current/functions-matching.html): LIKE의 `%`, `_` 패턴 의미와 escape를 반영했다.
- [PostgreSQL Documentation - pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): trigram 기반 유사/substring 검색 인덱스 가능성을 반영했다.
- [MySQL 8.4 Reference Manual - Pattern Matching](https://dev.mysql.com/doc/refman/8.4/en/pattern-matching.html): MySQL LIKE 패턴 매칭과 wildcard 동작을 반영했다.

## 자체 검수

이 유닛은 LIKE, prefix search, leading wildcard, wildcard escape, case-insensitive search, trigram, full-text처럼 LIKE 검색 전용 개념으로 구성했다. 예시도 이메일 prefix와 상품명 substring을 대비하므로 인덱스 미사용 조건 유닛과 겹치지 않게 검색 요구에 집중한다.
