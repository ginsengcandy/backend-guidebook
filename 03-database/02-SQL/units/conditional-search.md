# 조건 검색

## 학습 목표

- WHERE 절에서 비교, 범위, IN, LIKE, NULL, boolean 조건을 안전하게 작성할 수 있다.
- 동적 검색 조건과 optional parameter가 SQL 결과와 실행 계획에 미치는 영향을 이해한다.
- 백엔드 검색 API에서 SQL injection, null 처리, 빈 문자열, 날짜 범위 오류를 피할 수 있다.

## 핵심 개념

조건 검색은 WHERE 절로 필요한 행만 선택하는 작업이다. equality, range, set membership, pattern matching, null check, boolean expression을 조합한다.

비교 조건은 `=`, `<>`, `<`, `<=`, `>`, `>=`를 사용한다. 범위 검색은 보통 `created_at >= start AND created_at < end`처럼 반열린 구간을 사용하면 날짜/시간 경계 실수를 줄인다.

`IN`은 여러 후보 값 중 하나와 일치하는지 확인한다. 후보가 너무 많으면 SQL 길이, plan cache, DB parameter 제한 문제가 생길 수 있어 임시 테이블, join, batch 분리를 검토한다.

`LIKE`는 문자열 패턴 검색이다. `prefix%`는 인덱스를 활용할 수 있는 경우가 많지만, `%keyword%`는 일반 B-tree 인덱스를 활용하기 어렵다. 전문 검색이나 trigram index가 필요할 수 있다.

## 동작 원리

SQL의 null은 일반 비교로 찾을 수 없다. `column = NULL`은 unknown이 되므로 `IS NULL`을 사용한다. `NOT IN`과 null이 섞이면 결과가 예상과 달라질 수 있다.

AND와 OR 조합은 괄호가 중요하다. `status = 'PAID' AND user_id = 1 OR user_id = 2`는 의도와 다르게 user 2의 모든 상태를 포함할 수 있다. 조건을 명확히 그룹화한다.

동적 조건은 optional parameter에 따라 WHERE가 달라진다. `(:name IS NULL OR name = :name)` 패턴은 편하지만 optimizer가 인덱스를 효과적으로 쓰기 어려울 수 있다. 조건이 많고 성능이 중요하면 실제 필요한 predicate만 조립한다.

## 백엔드 실무 연결

검색 API는 빈 문자열과 null을 구분해야 한다. null은 조건 없음, 빈 문자열은 실제 빈 문자열 검색인지, trim 후 조건 없음인지 정책이 필요하다.

날짜 검색은 end inclusive보다 end exclusive가 안전하다. `2026-06-16` 하루를 검색할 때 `<= '2026-06-16 23:59:59'`는 정밀도 문제를 만들 수 있다. `>= 2026-06-16 00:00 AND < 2026-06-17 00:00`이 명확하다.

SQL injection 방지는 문자열 결합이 아니라 bind parameter를 사용한다. 검색어가 LIKE 패턴에 들어갈 때는 `%`, `_` escape 정책도 필요하다.

## 예시

```sql
SELECT order_id, status, created_at
FROM orders
WHERE user_id = :userId
  AND status IN ('PAID', 'SHIPPED')
  AND created_at >= :startAt
  AND created_at < :endAt
ORDER BY created_at DESC, order_id DESC
LIMIT 50;
```

사용자, 상태 집합, 반열린 시간 구간을 함께 사용하는 조건 검색이다. 정렬 key와 WHERE 조건에 맞는 복합 인덱스를 함께 검토한다.

## 흔한 실수

- null 비교를 `=`로 한다.
  ```sql
  WHERE canceled_at = NULL
  ```
- 날짜 종료 조건을 inclusive로 대충 잡는다.
  ```sql
  WHERE created_at <= '2026-06-16 23:59:59'
  ```
- OR 괄호를 빼먹는다.
  ```sql
  WHERE status = 'PAID' AND user_id = 1 OR user_id = 2
  ```

## 체크 질문

1. `IS NULL`이 필요한 이유는 SQL null의 어떤 특성 때문인가?
2. 날짜 검색에서 반열린 구간이 안전한 이유는 무엇인가?
3. `%keyword%` LIKE 검색이 일반 B-tree 인덱스와 잘 맞지 않는 이유는 무엇인가?
4. Optional parameter를 OR 조건으로 처리하면 실행 계획에 어떤 문제가 생길 수 있는가?

## 요약

조건 검색은 WHERE 절로 equality, range, IN, LIKE, NULL, AND/OR 조건을 조합하는 작업이다. 백엔드에서는 null/빈 문자열 정책, 반열린 날짜 구간, bind parameter, LIKE escape, 동적 predicate 조립과 인덱스 활용을 함께 고려해야 한다.

## 참고 출처

- [PostgreSQL Documentation - Comparison Functions and Operators](https://www.postgresql.org/docs/current/functions-comparison.html): 비교 연산자와 null 비교 의미를 반영했다.
- [PostgreSQL Documentation - Pattern Matching](https://www.postgresql.org/docs/current/functions-matching.html): LIKE 패턴과 문자열 검색 동작을 반영했다.
- [MySQL 8.4 Reference Manual - Problems with NULL Values](https://dev.mysql.com/doc/refman/8.4/en/problems-with-null.html): NULL 비교와 `IS NULL` 필요성을 반영했다.

## 자체 검수

이 유닛은 WHERE, IN, LIKE, IS NULL, range predicate, dynamic condition, SQL injection, half-open interval처럼 조건 검색 전용 개념으로 구성했다. 예시도 주문 검색 필터라 페이징이나 집계 쿼리와 초점이 다르다.
