# 테이블, 행, 컬럼

## 학습 목표

- 테이블, 행, 컬럼이 관계형 모델에서 각각 어떤 역할을 하는지 설명할 수 있다.
- column type, nullability, default, row, schema, relation 용어를 백엔드 모델링과 연결할 수 있다.
- Entity/DTO/테이블을 같은 것으로 취급하는 실수를 피할 수 있다.

## 핵심 개념

관계형 데이터베이스에서 테이블은 같은 종류의 데이터를 행(row)과 컬럼(column)으로 저장하는 구조다. 테이블은 보통 비즈니스 개념 하나를 표현한다. `orders` 테이블은 주문을, `users` 테이블은 사용자를, `order_lines` 테이블은 주문의 개별 상품 항목을 표현한다.

행은 테이블 안의 한 개 record다. `orders`의 한 행은 주문 한 건을 의미한다. 컬럼은 각 행이 가질 속성을 정의한다. `order_id`, `user_id`, `status`, `created_at` 같은 컬럼은 값의 의미와 타입을 가진다.

Schema는 테이블, 컬럼, 타입, 제약조건, 인덱스 같은 구조 정의 전체를 말한다. 백엔드 코드의 class 구조와 DB schema는 닮을 수 있지만 동일하지 않다. 한 entity가 여러 테이블로 저장될 수 있고, 한 API response DTO가 여러 테이블을 join한 결과일 수도 있다.

컬럼 타입은 저장 가능 값과 비교/정렬/계산 방식을 결정한다. 숫자, 문자열, timestamp, boolean, JSON, enum-like varchar 선택은 단순 취향이 아니라 인덱스, 정렬, validation, migration 비용에 영향을 준다.

## 동작 원리

INSERT는 테이블에 새 행을 추가한다. 각 컬럼에는 명시한 값, default 값, 또는 null이 들어간다. 컬럼이 `NOT NULL`이면 null 저장이 거부된다. 타입이 맞지 않거나 제약조건을 위반하면 DB는 오류를 반환한다.

SELECT는 테이블의 행을 읽고, WHERE 조건으로 행을 걸러내고, projection으로 필요한 컬럼만 반환한다. `SELECT *`는 모든 컬럼을 반환하므로 schema 변경 시 API나 배치가 예상치 못한 데이터를 더 읽게 될 수 있다.

UPDATE는 조건에 맞는 행의 컬럼 값을 바꾼다. DELETE는 행을 제거한다. 조건절을 빼먹은 UPDATE/DELETE는 테이블 전체에 영향을 줄 수 있으므로 운영 DB에서는 transaction, row count 확인, 백업, 권한 분리가 중요하다.

Null은 "값이 없음" 또는 "알 수 없음"을 표현한다. 빈 문자열, 0, false와 다르다. SQL의 null 비교는 일반 값 비교와 다르게 동작하므로 `= NULL`이 아니라 `IS NULL`을 사용한다.

## 백엔드 실무 연결

테이블은 API 응답 모양이 아니라 저장할 사실의 단위로 설계한다. 주문 목록 API가 사용자 이름과 상품명을 함께 반환한다고 해서 `orders` 테이블에 user_name과 product_name을 모두 넣으면 중복과 갱신 문제가 생긴다.

컬럼 nullability는 도메인 규칙을 DB에도 표현하는 장치다. 주문 `status`가 없으면 안 된다면 애플리케이션 validation뿐 아니라 `NOT NULL`도 두는 것이 안전하다.

시간 컬럼은 의미를 명확히 해야 한다. `created_at`, `paid_at`, `canceled_at`은 서로 다른 사건 시각이다. 하나의 `updated_at`으로 모든 비즈니스 상태를 추론하려 하면 장애 분석이 어려워진다.

## 예시

```sql
CREATE TABLE orders (
    order_id BIGINT PRIMARY KEY,
    user_id BIGINT NOT NULL,
    status VARCHAR(30) NOT NULL,
    total_amount BIGINT NOT NULL,
    created_at TIMESTAMP NOT NULL,
    paid_at TIMESTAMP NULL
);
```

이 테이블은 주문 한 건을 한 행으로 표현한다. `paid_at`은 아직 결제되지 않은 주문에 null이 가능하지만, `status`와 `created_at`은 모든 주문에 반드시 필요하므로 `NOT NULL`이다.

## 흔한 실수

- API 응답 모양 그대로 테이블을 만든다.
  ```sql
  CREATE TABLE order_page_response (
      order_id BIGINT,
      user_name VARCHAR(100),
      product_names TEXT
  );
  ```
- 모든 컬럼을 nullable로 둔다.
  ```sql
  status VARCHAR(30) NULL
  ```
- null 비교를 잘못한다.
  ```sql
  SELECT * FROM orders WHERE paid_at = NULL;
  ```

## 체크 질문

1. 테이블, 행, 컬럼은 각각 어떤 데이터 모델링 단위를 의미하는가?
2. API DTO와 테이블 schema를 동일하게 만들면 어떤 문제가 생길 수 있는가?
3. `NULL`, 빈 문자열, 0은 왜 같은 값이 아닌가?
4. 컬럼 타입과 nullability는 백엔드 validation과 어떻게 연결되는가?

## 요약

테이블은 같은 종류의 사실을 행과 컬럼으로 저장하는 구조다. 행은 개별 record이고, 컬럼은 속성과 타입, nullability를 정의한다. 백엔드에서는 API 응답 모양과 저장 모델을 구분하고, 도메인 규칙을 컬럼 타입과 제약조건으로도 표현해야 한다.

## 참고 출처

- [PostgreSQL Documentation - Table Basics](https://www.postgresql.org/docs/current/ddl-basics.html): 테이블, 컬럼, 행, default, nullability 같은 DDL 기본 구조를 반영했다.
- [PostgreSQL Documentation - Data Types](https://www.postgresql.org/docs/current/datatype.html): 컬럼 타입이 저장 값과 연산을 결정한다는 설명에 반영했다.
- [MySQL 8.4 Reference Manual - CREATE TABLE](https://dev.mysql.com/doc/refman/8.4/en/create-table.html): 테이블 생성 시 컬럼 정의와 제약을 지정하는 SQL 구조를 반영했다.

## 자체 검수

이 유닛은 table, row, column, schema, column type, nullability, default, projection처럼 테이블 구조 전용 용어로 구성했다. 예시도 주문 테이블의 컬럼 설계와 null 의미를 다루므로 키, 인덱스, JOIN 유닛에 그대로 붙일 수 없다.
