# 기본키, 외래키

## 학습 목표

- 기본키와 외래키가 각각 행 식별과 참조 무결성을 담당한다는 점을 설명할 수 있다.
- surrogate key, natural key, composite key, referential integrity, cascade를 구분할 수 있다.
- 백엔드에서 ID 설계, 연관관계 저장, 삭제 정책을 안전하게 모델링할 수 있다.

## 핵심 개념

기본키(Primary Key)는 테이블에서 각 행을 유일하게 식별하는 컬럼 또는 컬럼 조합이다. 기본키는 중복될 수 없고 null일 수 없다. `orders.order_id`는 주문 한 건을 찾는 안정적인 식별자다.

외래키(Foreign Key)는 한 테이블의 값이 다른 테이블의 후보키 또는 기본키를 참조하도록 보장하는 제약조건이다. `orders.user_id`가 `users.user_id`를 참조하면 존재하지 않는 사용자 ID로 주문을 만들 수 없다.

Surrogate key는 DB가 생성한 인공 식별자다. `BIGINT AUTO_INCREMENT`, sequence, UUID가 대표적이다. Natural key는 이메일, 주민등록번호, 상품 코드처럼 업무적으로 의미 있는 값이다. 자연키는 바뀔 수 있고 개인정보일 수 있으므로 기본키로 쓸 때 신중해야 한다.

Composite key는 둘 이상의 컬럼으로 식별자를 구성한다. `order_lines(order_id, line_no)`처럼 부모 안에서만 line 번호가 유일한 경우에 쓸 수 있다.

## 동작 원리

DB는 기본키에 uniqueness와 not null을 강제한다. 많은 DB는 기본키를 위한 인덱스를 자동으로 만든다. 애플리케이션이 같은 ID를 두 번 insert하면 duplicate key 오류가 난다.

외래키는 insert/update/delete 시 참조 관계를 검사한다. 자식 row가 참조하는 부모 row가 없으면 insert/update가 실패한다. 부모 row 삭제 시에는 `RESTRICT`, `NO ACTION`, `CASCADE`, `SET NULL` 같은 정책을 선택할 수 있다.

Cascade delete는 강력하지만 위험하다. 사용자 삭제 시 주문까지 자동 삭제되면 회계/감사 데이터가 사라질 수 있다. 업무적으로 "삭제"가 물리 삭제인지 비활성화인지 먼저 정해야 한다.

## 백엔드 실무 연결

ID는 API와 로그, 이벤트에 오래 남는다. Auto-increment key는 단순하지만 외부 노출 시 생성량 추측이 가능하고 shard/분산 생성에서 제약이 있다. UUID/ULID는 분산 생성에 유리하지만 인덱스 locality와 저장 크기를 고려해야 한다.

외래키를 DB에 두지 않고 애플리케이션에서만 검증하면 batch, admin script, 다른 서비스 경로에서 무결성이 깨질 수 있다. 성능이나 운영 이유로 FK를 생략하더라도 그 책임을 어디서 보장할지 문서화해야 한다.

삭제 정책은 도메인 정책이다. 주문이 있는 사용자를 삭제할 수 있는지, 익명화할지, soft delete할지 결정해야 한다. FK cascade는 기술 설정이지만 실제 의미는 비즈니스 규칙이다.

## 예시

```sql
CREATE TABLE users (
    user_id BIGINT PRIMARY KEY,
    email VARCHAR(255) NOT NULL UNIQUE
);

CREATE TABLE orders (
    order_id BIGINT PRIMARY KEY,
    user_id BIGINT NOT NULL,
    CONSTRAINT fk_orders_user
        FOREIGN KEY (user_id) REFERENCES users(user_id)
        ON DELETE RESTRICT
);
```

`orders.user_id`는 반드시 존재하는 사용자만 참조한다. `ON DELETE RESTRICT`는 주문이 있는 사용자를 물리 삭제하지 못하게 막는다.

## 흔한 실수

- 업무적으로 바뀔 수 있는 값을 기본키로 쓴다.
  ```sql
  email VARCHAR(255) PRIMARY KEY
  ```
- cascade 삭제 의미를 검토하지 않는다.
  ```sql
  FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE CASCADE
  ```
- 외래키 없이 ID 컬럼 이름만 맞춰 관계가 보장된다고 생각한다.
  ```sql
  user_id BIGINT NOT NULL -- REFERENCES 없음
  ```

## 체크 질문

1. 기본키와 unique constraint는 어떤 점에서 비슷하고 어떤 점에서 다른가?
2. 외래키가 참조 무결성을 보장한다는 말은 무엇인가?
3. Surrogate key와 natural key 선택에서 고려해야 할 변경 가능성은 무엇인가?
4. `ON DELETE CASCADE`를 주문 데이터에 적용하기 전에 어떤 업무 규칙을 확인해야 하는가?

## 요약

기본키는 행을 유일하게 식별하고, 외래키는 테이블 사이의 참조 무결성을 보장한다. ID 설계는 API, 로그, 이벤트, 분산 생성, 개인정보와 연결된다. 삭제 정책과 cascade는 기술 옵션이 아니라 도메인 규칙을 반영해야 한다.

## 참고 출처

- [PostgreSQL Documentation - Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html): primary key, foreign key, unique, not null, referential action 설명을 반영했다.
- [MySQL 8.4 Reference Manual - FOREIGN KEY Constraints](https://dev.mysql.com/doc/refman/8.4/en/create-table-foreign-keys.html): 외래키와 cascade/restrict 동작 설명을 반영했다.
- [PostgreSQL Documentation - Identity Columns](https://www.postgresql.org/docs/current/ddl-identity-columns.html): surrogate key 생성 방식의 배경으로 identity column 설명을 참고했다.

## 자체 검수

이 유닛은 primary key, foreign key, surrogate key, natural key, composite key, referential integrity, cascade처럼 키 설계 전용 용어로 작성했다. 예시도 사용자-주문 참조와 삭제 정책이라 테이블/컬럼이나 JOIN 유닛과 명확히 구분된다.
