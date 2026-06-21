# 제약조건

## 학습 목표

- NOT NULL, UNIQUE, CHECK, PRIMARY KEY, FOREIGN KEY 제약조건의 역할을 설명할 수 있다.
- 애플리케이션 validation과 DB constraint의 책임 차이를 이해한다.
- 백엔드에서 동시성, 데이터 정합성, 마이그레이션 관점으로 제약조건을 설계할 수 있다.

## 핵심 개념

제약조건은 테이블에 저장될 수 있는 값을 DB가 강제하는 규칙이다. 애플리케이션 코드가 버그를 가지거나 여러 서버 인스턴스가 동시에 요청을 처리해도, DB constraint는 마지막 방어선으로 데이터 무결성을 지킨다.

`NOT NULL`은 컬럼에 null을 허용하지 않는다. `UNIQUE`는 하나 또는 여러 컬럼 조합의 중복을 막는다. `CHECK`는 값이 특정 조건을 만족하도록 한다. `PRIMARY KEY`는 행 식별을, `FOREIGN KEY`는 참조 무결성을 보장한다.

제약조건은 도메인 규칙 중 DB가 확실히 알 수 있는 부분을 표현한다. "주문 금액은 0 이상"은 CHECK로 표현할 수 있지만, "VIP 고객은 특정 기간에만 무료 배송"처럼 외부 상태와 복잡한 정책이 필요한 규칙은 애플리케이션 로직이 더 적합할 수 있다.

## 동작 원리

INSERT나 UPDATE가 실행되면 DB는 관련 제약조건을 검사한다. 위반이 있으면 statement는 실패하고 오류를 반환한다. transaction 안에서는 오류가 transaction 상태에 영향을 줄 수 있으므로 예외 처리와 rollback 정책을 함께 설계해야 한다.

UNIQUE constraint는 동시성에서 특히 중요하다. 두 요청이 동시에 "이 이메일이 없네"라고 애플리케이션에서 확인한 뒤 insert하면 race condition이 생긴다. DB unique constraint가 있으면 둘 중 하나는 실패하고, 애플리케이션은 이를 중복 가입 오류로 변환한다.

CHECK constraint는 row 내부 값만 검증하는 데 적합하다. PostgreSQL은 CHECK 조건이 true 또는 null이면 통과하는 특성이 있으므로, null 금지도 필요하면 NOT NULL을 함께 둬야 한다.

## 백엔드 실무 연결

회원 가입에서 이메일 중복은 `SELECT` 후 `INSERT`만으로 막지 않는다. `UNIQUE(email)`을 두고 duplicate key 예외를 409 Conflict나 validation error로 변환한다.

마이그레이션에서 기존 데이터가 제약조건을 위반하면 DDL이 실패한다. `NOT NULL`을 추가하기 전에는 기존 null 데이터를 채우고, default를 정하고, 배포 순서를 조정해야 한다.

제약조건 이름은 운영에 중요하다. `uk_users_email`처럼 이름을 명확히 두면 오류 로그에서 어떤 규칙이 깨졌는지 빨리 알 수 있다.

## 예시

```sql
CREATE TABLE coupons (
    coupon_id BIGINT PRIMARY KEY,
    code VARCHAR(50) NOT NULL,
    discount_amount BIGINT NOT NULL,
    expires_at TIMESTAMP NOT NULL,
    CONSTRAINT uk_coupons_code UNIQUE (code),
    CONSTRAINT ck_coupons_discount_positive CHECK (discount_amount > 0)
);
```

쿠폰 코드는 중복될 수 없고, 할인 금액은 0보다 커야 한다. 이 규칙은 애플리케이션 validation과 DB constraint 양쪽에 두는 것이 안전하다.

## 흔한 실수

- 애플리케이션 validation만 믿고 DB 제약을 두지 않는다.
  ```sql
  email VARCHAR(255) NOT NULL -- UNIQUE 없음
  ```
- CHECK와 NULL의 관계를 놓친다.
  ```sql
  discount_amount BIGINT CHECK (discount_amount > 0) -- NULL은 통과 가능
  ```
- 제약조건 이름을 자동 생성에만 맡겨 운영 로그 해석이 어렵다.
  ```text
  constraint "users_email_key_239ab" violated
  ```

## 체크 질문

1. 애플리케이션 validation과 DB constraint를 함께 두는 이유는 무엇인가?
2. UNIQUE constraint가 동시 가입 요청에서 race condition을 어떻게 막는가?
3. CHECK constraint와 NOT NULL을 함께 고려해야 하는 이유는 무엇인가?
4. 제약조건 이름이 운영 장애 분석에 도움이 되는 이유는 무엇인가?

## 요약

제약조건은 DB가 데이터 무결성을 강제하는 규칙이다. NOT NULL, UNIQUE, CHECK, PRIMARY KEY, FOREIGN KEY는 애플리케이션 버그와 동시성 상황에서도 잘못된 데이터 저장을 막는 마지막 방어선이다. 백엔드에서는 validation, exception mapping, migration 순서, constraint naming을 함께 설계해야 한다.

## 참고 출처

- [PostgreSQL Documentation - Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html): NOT NULL, UNIQUE, CHECK, PRIMARY KEY, FOREIGN KEY 동작을 반영했다.
- [MySQL 8.4 Reference Manual - Constraints](https://dev.mysql.com/doc/refman/8.4/en/create-table-check-constraints.html): CHECK constraint와 테이블 제약조건 정의를 반영했다.
- [PostgreSQL Documentation - Error Codes](https://www.postgresql.org/docs/current/errcodes-appendix.html): unique violation 등 DB 오류를 애플리케이션 예외로 매핑하는 관점을 반영했다.

## 자체 검수

이 유닛은 NOT NULL, UNIQUE, CHECK, constraint violation, duplicate key, migration처럼 제약조건 전용 개념으로 구성했다. 예시도 쿠폰 코드와 할인 금액 무결성이라 기본키/외래키나 인덱스 유닛과 초점이 다르다.
