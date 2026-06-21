# 값 객체와 엔티티

## 학습 목표

- 값 객체와 엔티티를 식별자, 생명주기, 동등성 기준으로 구분할 수 있다.
- 불변 값 객체가 도메인 규칙과 타입 안전성에 주는 장점을 이해한다.
- 백엔드에서 JPA entity, DTO, value object를 섞어 쓰는 실수를 피할 수 있다.

## 핵심 개념

엔티티(Entity)는 식별자와 생명주기를 가진 객체다. 같은 주문은 배송지나 상태가 바뀌어도 같은 `orderId`를 가진다면 같은 엔티티다. 동등성의 중심은 보통 identity다.

값 객체(Value Object)는 식별자가 아니라 값 자체로 동등성을 판단하는 객체다. `Money(1000, KRW)`, `Email("a@example.com")`, `Period(start, end)`는 같은 값이면 같은 개념이다. 값 객체는 보통 불변으로 만든다.

Microsoft DDD 문서는 entity를 identity로 추적되는 객체로, value object를 identity가 없고 속성 값으로 설명되는 객체로 다룬다. 이 유닛은 그 구분을 백엔드 entity/value object 설계 기준에 반영했다.

## 동작 원리

값 객체는 생성자에서 유효성을 검증하고, setter 없이 불변으로 유지한다. `Email` 타입은 문자열 하나를 감싸지만, 형식 검증과 lower-case normalization 정책을 담을 수 있다. 단순 `String email`보다 규칙이 모인다.

엔티티는 상태 전이를 가진다. 주문 엔티티는 생성, 결제, 배송, 취소 같은 생명주기를 거치며 같은 식별자를 유지한다. 따라서 equals/hashCode 설계가 값 객체보다 어렵다. DB 저장 전 id가 없거나 JPA proxy가 개입할 수 있기 때문이다.

DTO는 값 객체나 엔티티와 목적이 다르다. DTO는 계층 간 데이터 전달을 위한 모양이고, 도메인 규칙을 지키는 책임은 약하다. API 요청 DTO를 그대로 엔티티로 쓰면 외부 계약이 도메인 내부 구조를 흔든다.

## 백엔드 실무 연결

금액을 `int price`와 `String currency`로 흩어두면 음수 금액, 통화 불일치, 반올림 정책 누락이 곳곳에서 생긴다. `Money` 값 객체는 add, subtract, compare 같은 연산에서 같은 통화인지 검사할 수 있다.

JPA `@Entity`는 DB mapping annotation이고, DDD entity 개념과 완전히 같지는 않다. JPA entity가 도메인 entity 역할을 할 수 있지만, lazy loading, proxy, 기본 생성자, equals/hashCode 제약을 함께 고려해야 한다.

API response에 entity를 그대로 반환하면 내부 필드와 연관관계가 외부에 노출된다. Entity는 domain/persistence 생명주기를 갖고, DTO는 API 계약을 갖는다. 둘을 분리하면 각각의 변경 이유를 나눌 수 있다.

## 예시

```java
public record Money(long amount, String currency) {
    public Money {
        if (amount < 0) {
            throw new IllegalArgumentException("amount must be non-negative");
        }
        if (currency == null || currency.isBlank()) {
            throw new IllegalArgumentException("currency required");
        }
    }

    public Money add(Money other) {
        if (!currency.equals(other.currency)) {
            throw new IllegalArgumentException("currency mismatch");
        }
        return new Money(amount + other.amount, currency);
    }
}
```

`Money`는 값 객체다. 같은 amount/currency면 같은 값이고, 통화 불일치 규칙을 내부에 가진다.

## 흔한 실수

- 값 객체를 원시 타입 여러 개로 흩어둔다.
  ```java
  long amount;
  String currency;
  ```
- Entity를 API DTO로 직접 반환한다.
  ```java
  public OrderEntity getOrder(Long id) { return repository.findById(id).get(); }
  ```
- 값 객체를 mutable하게 만든다.
  ```java
  money.setAmount(0);
  ```

## 체크 질문

1. 엔티티와 값 객체의 동등성 기준은 어떻게 다른가?
2. 값 객체를 불변으로 만드는 것이 도메인 규칙에 어떤 도움을 주는가?
3. JPA entity와 DDD entity를 동일시하면 어떤 제약을 놓칠 수 있는가?
4. DTO와 entity를 분리하면 어떤 변경 이유를 나눌 수 있는가?

## 요약

엔티티는 식별자와 생명주기를 중심으로 추적되는 객체이고, 값 객체는 속성 값 자체로 동등성을 판단하는 불변 객체다. 백엔드에서는 금액, 이메일, 기간 같은 개념을 값 객체로 모델링하면 원시 타입 남용을 줄이고 규칙을 모을 수 있다. Entity와 DTO는 변경 이유가 다르므로 직접 노출을 피한다.

## 참고 출처

- [Microsoft - Implement value objects](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/implement-value-objects): value object가 identity 없이 속성으로 비교된다는 DDD 설명을 반영했다.
- [Microsoft - Domain entities](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/domain-entities): entity가 identity와 생명주기로 추적된다는 설명을 반영했다.
- [Martin Fowler - Value Object](https://martinfowler.com/bliki/ValueObject.html): 값 객체의 equality와 작은 도메인 개념 모델링 관점을 반영했다.

## 자체 검수

이 유닛은 entity, value object, identity, lifecycle, equality, Money, DTO separation처럼 값 객체와 엔티티 구분에 특화되어 있다. 예시도 `Money` 값 객체의 통화 검증과 불변 연산이라 일반 도메인 모델 유닛과 겹치지 않는다.
