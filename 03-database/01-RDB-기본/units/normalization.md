# 정규화

## 학습 목표

- 정규화가 중복을 줄이고 삽입/수정/삭제 이상을 줄이는 schema 설계 과정임을 설명할 수 있다.
- 1NF, 2NF, 3NF의 핵심 아이디어를 백엔드 테이블 설계에 적용할 수 있다.
- 도메인 모델과 RDB schema를 설계할 때 중복 저장과 참조 분리를 판단할 수 있다.

## 핵심 개념

정규화는 관계형 데이터베이스에서 데이터 중복과 이상 현상을 줄이기 위해 테이블을 구조화하는 과정이다. Wikipedia의 정규화 설명은 관계를 normal form에 맞춰 구성해 redundancy를 줄이고 data integrity를 개선하는 과정이라고 정리한다. 이 유닛은 그 관점을 백엔드 주문/회원 schema 설계에 반영했다.

삽입 이상은 어떤 사실을 저장하고 싶은데 다른 사실이 없으면 저장하지 못하는 문제다. 수정 이상은 같은 값이 여러 곳에 중복 저장되어 일부만 바뀌는 문제다. 삭제 이상은 한 사실을 지우다가 보존해야 할 다른 사실까지 사라지는 문제다.

1NF는 컬럼 값이 반복 그룹이나 배열이 아니라 원자적인 값이어야 한다는 아이디어다. 2NF는 복합키의 일부에만 의존하는 컬럼을 분리하는 것이다. 3NF는 키가 아닌 컬럼이 다른 키가 아닌 컬럼에 의존하지 않도록 분리한다.

## 동작 원리

주문 테이블에 `user_name`, `user_email`, `product_name`, `category_name`을 모두 넣으면 조회는 쉬워 보인다. 하지만 사용자가 이메일을 바꾸면 과거 주문 행 전체를 수정해야 할지, 주문 시점 이메일로 남겨야 할지 정책이 불명확해진다.

정규화는 종속성을 기준으로 테이블을 나눈다. 사용자 정보는 `users`, 상품 정보는 `products`, 주문은 `orders`, 주문 상품은 `order_lines`에 둔다. 주문과 상품의 다대다 관계는 중간 테이블인 주문 라인으로 표현한다.

정규화는 JOIN을 늘릴 수 있다. 하지만 중복을 줄이고 무결성을 강화한다. 조회 성능만 보고 처음부터 모든 값을 한 테이블에 넣으면 쓰기와 변경 요구에서 비용이 커진다.

## 백엔드 실무 연결

회원 이메일은 사용자 프로필의 속성이고 주문의 속성이 아니다. 주문 시점 이메일을 영수증 목적으로 보관해야 한다면 그것은 "현재 사용자 이메일"이 아니라 "주문 시점 연락처 snapshot"이라는 별도 의미로 컬럼을 둬야 한다.

상품명도 마찬가지다. 현재 상품명은 `products.name`이지만 주문 영수증의 상품명은 구매 시점 snapshot일 수 있다. 정규화와 snapshot 저장은 서로 모순이 아니라 의미가 다른 데이터를 분리하는 일이다.

정규화는 ORM 연관관계 설계에도 영향을 준다. 다대다를 단순 `@ManyToMany`로 숨기면 수량, 가격, 할인 금액 같은 관계 속성을 둘 곳이 없다. 중간 entity를 명시하는 편이 실무 주문 모델에 맞다.

## 예시

```sql
CREATE TABLE orders (
    order_id BIGINT PRIMARY KEY,
    user_id BIGINT NOT NULL
);

CREATE TABLE order_lines (
    order_id BIGINT NOT NULL,
    line_no INT NOT NULL,
    product_id BIGINT NOT NULL,
    quantity INT NOT NULL,
    unit_price BIGINT NOT NULL,
    PRIMARY KEY (order_id, line_no)
);
```

주문과 주문 상품을 분리하면 한 주문에 여러 상품을 담을 수 있고, 주문 라인마다 수량과 구매 당시 단가를 저장할 수 있다.

## 흔한 실수

- 반복 값을 한 컬럼에 문자열로 저장한다.
  ```sql
  product_ids VARCHAR(1000) -- '1,2,3'
  ```
- 현재 값과 시점 snapshot의 의미를 구분하지 않는다.
  ```sql
  orders.user_email -- 현재 이메일인지 주문 시점 이메일인지 불명확
  ```
- 다대다 관계의 중간 속성을 무시한다.
  ```java
  @ManyToMany List<Product> products; // quantity, unitPrice를 둘 곳이 없음
  ```

## 체크 질문

1. 정규화가 줄이려는 삽입/수정/삭제 이상은 각각 무엇인가?
2. 1NF에서 반복 그룹을 컬럼 하나에 넣지 말라는 이유는 무엇인가?
3. 현재 상품명과 주문 시점 상품명은 왜 다른 의미의 데이터인가?
4. 주문-상품 관계에서 중간 테이블이 필요한 이유는 무엇인가?

## 요약

정규화는 데이터 중복과 이상 현상을 줄이기 위해 테이블을 의미와 종속성 기준으로 나누는 설계 과정이다. 1NF, 2NF, 3NF는 원자값, 부분 종속 제거, 이행 종속 제거를 중심으로 한다. 백엔드에서는 현재 상태와 시점 snapshot의 의미를 구분하고, 다대다 관계의 중간 속성을 명시해야 한다.

## 참고 출처

- [Database normalization - Wikipedia](https://en.wikipedia.org/wiki/Database_normalization): normal form, redundancy 감소, insertion/update/delete anomaly 설명을 반영했다.
- [PostgreSQL Documentation - Table Basics](https://www.postgresql.org/docs/current/ddl-basics.html): 테이블 분해와 컬럼 설계의 기본 DDL 맥락을 반영했다.
- [Microsoft - Data modeling for relational databases](https://learn.microsoft.com/en-us/azure/architecture/data-guide/relational-data/data-modeling): 관계형 모델링에서 entity, relationship, normalization 관점을 반영했다.

## 자체 검수

이 유닛은 normalization, 1NF, 2NF, 3NF, redundancy, insertion/update/delete anomaly, snapshot처럼 정규화 전용 개념으로 구성했다. 예시도 주문과 주문 라인 분해라 반정규화나 JOIN 유닛과 구별된다.
