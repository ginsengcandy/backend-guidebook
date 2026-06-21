# SQL Injection

## 학습 목표

SQL Injection이 사용자 입력이 SQL 문법으로 해석되어 쿼리 의미를 바꾸는 취약점임을 이해한다. Prepared statement, parameter binding, ORM query parameter, allowlist, dynamic order by 방어를 설명할 수 있어야 한다.

## 핵심 개념

SQL Injection은 입력값이 데이터가 아니라 SQL 코드로 결합될 때 발생한다. 로그인 쿼리에 `' OR '1'='1`이 들어가 인증 우회가 되거나, 검색 조건에 `'; drop table users; --`가 들어가 파괴적 쿼리가 실행될 수 있다.

Prepared statement는 SQL 구조와 값을 분리한다. `where email = ?`처럼 placeholder를 두고 값은 parameter로 바인딩하면 DB는 입력을 SQL 문법이 아니라 데이터로 처리한다. OWASP는 parameterized query를 SQL Injection의 1차 방어로 권장한다.

ORM을 사용해도 안전이 자동 보장되지는 않는다. JPQL이나 native SQL을 문자열 연결로 만들면 injection이 가능하다. QueryDSL, Criteria, named parameter를 사용해 값을 바인딩해야 한다.

동적 ORDER BY와 컬럼명은 parameter binding으로 처리하기 어렵다. 이때는 클라이언트 입력을 허용된 sort key allowlist에 매핑해야 한다. 테이블명, 컬럼명, 방향 문자열을 그대로 붙이면 위험하다.

## 동작 원리

취약한 코드는 사용자 입력을 SQL 문자열에 직접 붙인다. DB parser는 완성된 문자열을 SQL로 해석하므로 입력 안의 quote, comment, boolean expression이 쿼리 구조를 바꾼다. Prepared statement는 SQL parse 단계에서 구조가 고정되고, 값은 별도로 전달되어 구조를 바꾸지 못한다.

Blind SQL Injection은 결과 화면에 직접 데이터가 나오지 않아도 true/false, 시간 지연, 오류 차이로 정보를 추출한다. 그래서 에러 메시지 숨김만으로는 방어가 되지 않는다.

권한 최소화도 필요하다. 애플리케이션 DB 계정이 DDL 권한까지 가지면 injection 피해가 커진다. 읽기/쓰기 권한과 schema 권한을 제한한다.

## 백엔드 실무 연결

관리자 주문 검색에서 keyword와 sort를 받는 API가 가장 흔한 위험 지점이다. keyword는 parameter binding으로 처리하고, sort는 `createdAt`, `amount` 같은 allowlist key만 허용한다. native query가 필요한 경우에도 named parameter를 사용한다.

OWASP SQL Injection Prevention Cheat Sheet는 prepared statement, stored procedure 주의, allowlist validation, escaping의 한계를 설명한다. PostgreSQL과 MySQL 문서도 prepared statement와 parameter binding을 제공한다. 이를 반영해 코드 리뷰에서는 문자열 SQL 조립을 우선 탐지한다.

## 예시

취약한 코드:

```java
String sql = "select * from users where email = '" + email + "'";
```

방어 코드:

```java
jdbcTemplate.query(
        "select * from users where email = ?",
        userRowMapper,
        email
);
```

동적 정렬 allowlist:

```java
String column = Map.of("createdAt", "created_at", "amount", "total_amount")
        .get(request.sort());
if (column == null) throw new BadRequestException("invalid sort");
```

## 흔한 실수

1. ORM을 쓰면 injection이 없다고 믿는다.

```java
entityManager.createQuery("select u from User u where u.email = '" + email + "'");
```

JPQL도 문자열 연결이면 위험하다. parameter binding을 사용한다.

2. ORDER BY를 그대로 붙인다.

```java
" order by " + sort
```

컬럼명은 바인딩되지 않는다. allowlist mapping을 사용한다.

3. 에러 메시지만 숨기면 충분하다고 본다.

Blind injection은 시간과 boolean 차이로도 가능하다. 쿼리 구조 분리가 근본 방어다.

4. DB 계정에 과도한 권한을 준다.

injection 성공 시 DDL/DROP 피해가 커진다. 최소 권한 DB 계정을 사용한다.

## 체크 질문

- Prepared statement가 SQL Injection을 막는 핵심 원리는 무엇인가?
- ORM/JPQL에서도 injection이 가능한 경우는 언제인가?
- Dynamic ORDER BY에는 parameter binding 대신 어떤 방어가 필요한가?
- Blind SQL Injection이 에러 메시지 숨김만으로 막히지 않는 이유는 무엇인가?

## 요약

SQL Injection은 입력이 SQL 구조로 해석될 때 발생한다. Prepared statement와 parameter binding을 기본으로 사용하고, 동적 식별자는 allowlist로 제한하며, DB 계정 권한을 최소화해야 한다.

## 참고 출처

- https://owasp.org/www-community/attacks/SQL_Injection : SQL Injection 공격 개념과 영향 범위를 반영했다.
- https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html : parameterized query, allowlist validation, 최소 권한 방어를 반영했다.
- https://docs.spring.io/spring-framework/reference/data-access/jdbc/core.html : Spring JDBC parameter binding 사용 방식을 예시에 반영했다.

## 자체 검수

이 유닛은 SQL Injection, prepared statement, parameter binding, dynamic ORDER BY allowlist, blind injection처럼 SQL Injection 전용 개념으로 작성했다. 예시와 실수도 SQL 문자열 연결, JPQL injection, DB 권한 문제에 집중되어 Command Injection과 구별된다.
