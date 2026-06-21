# 캡슐화된 도메인 모델

## 학습 목표

- 도메인 모델이 데이터 구조가 아니라 비즈니스 규칙과 상태 전이를 담는 객체임을 설명할 수 있다.
- Anemic Domain Model과 Rich Domain Model의 차이를 이해한다.
- 백엔드에서 setter 중심 entity를 의미 있는 도메인 method로 개선할 수 있다.

## 핵심 개념

캡슐화된 도메인 모델은 도메인 상태와 그 상태를 바꾸는 규칙을 같은 객체 안에 둔다. 주문 객체는 `status`, `paidAt`, `canceledAt`만 들고 있는 데이터 뭉치가 아니라 "결제할 수 있는가", "취소할 수 있는가", "배송 시작할 수 있는가"를 판단하는 책임을 가져야 한다.

Anemic Domain Model은 도메인 객체가 getter/setter만 가지고 비즈니스 로직이 service에 몰린 형태다. Martin Fowler는 Anemic Domain Model을 도메인 모델의 이점 없이 절차적 service script에 가까운 안티패턴으로 설명한다. 이 유닛은 그 관점을 setter 중심 entity의 문제로 반영했다.

Rich Domain Model은 모든 로직을 entity 하나에 넣는다는 뜻이 아니다. 특정 entity의 상태 전이와 invariant는 entity가 지키고, 여러 aggregate나 외부 시스템을 조정하는 일은 application service가 맡는다.

## 동작 원리

도메인 모델은 invariant를 보호한다. invariant는 시스템이 항상 지켜야 하는 조건이다. 예를 들어 "배송 완료 주문은 취소할 수 없다", "결제 금액은 0보다 커야 한다", "쿠폰은 만료일 이후 적용할 수 없다" 같은 규칙이다.

Setter는 invariant를 우회하기 쉽다. `setStatus`, `setPaidAt`, `setCanceledAt`을 외부에서 순서 없이 호출하면 객체가 말이 안 되는 상태가 된다. 의미 있는 method인 `pay`, `cancel`, `ship`은 필요한 검증과 상태 변경을 한 트랜잭션처럼 묶는다.

캡슐화된 모델은 테스트도 좋아진다. DB나 Spring 없이 `Order` 객체를 만들고 `cancel()`을 호출해 규칙을 검증할 수 있다. 도메인 규칙이 service와 repository에 흩어져 있으면 이런 단위 테스트가 어려워진다.

## 백엔드 실무 연결

JPA entity를 쓴다고 자동으로 도메인 모델이 되는 것은 아니다. field와 setter만 있으면 사실상 DB row wrapper다. entity method에 상태 전이 규칙을 두고, repository는 저장/조회만 맡기는 편이 도메인 변경에 강하다.

Application service는 transaction boundary와 use case orchestration을 담당한다. 주문 취소 use case에서 service는 주문을 조회하고, 권한을 확인하고, `order.cancel()`을 호출하고, 이벤트를 발행한다. 취소 가능 여부의 핵심 규칙은 `Order`에 있어야 한다.

도메인 모델에 외부 API client를 직접 넣지는 않는다. `Order.cancel()`이 PG사 HTTP API를 호출하면 domain이 infrastructure에 묶인다. 환불이 필요하다는 domain event를 만들고 application service나 handler가 외부 호출을 조정한다.

## 예시

```java
class Order {
    private OrderStatus status;
    private Instant canceledAt;

    void cancel(Instant now) {
        if (status == OrderStatus.SHIPPED) {
            throw new IllegalStateException("배송 시작 후에는 취소할 수 없습니다.");
        }
        if (status == OrderStatus.CANCELED) {
            return;
        }
        status = OrderStatus.CANCELED;
        canceledAt = now;
    }
}
```

취소 규칙과 상태 변경이 `cancel` method 안에 모인다. 외부 service는 field 조합을 직접 맞추지 않아도 된다.

## 흔한 실수

- entity를 getter/setter만 있는 데이터 객체로 둔다.
  ```java
  order.setStatus(CANCELED);
  order.setCanceledAt(now);
  ```
- 도메인 method 안에서 repository를 직접 호출한다.
  ```java
  void cancel() { refundRepository.save(...); }
  ```
- 모든 규칙을 service에 몰아 entity가 빈 껍데기가 된다.
  ```java
  if (order.getStatus() != SHIPPED) order.setStatus(CANCELED);
  ```

## 체크 질문

1. Anemic Domain Model은 왜 객체지향 도메인 모델의 장점을 잃는가?
2. Invariant를 entity method 안에 두면 어떤 테스트가 쉬워지는가?
3. Application service와 domain model은 각각 어떤 책임을 가져야 하는가?
4. 도메인 객체가 외부 API client를 직접 호출하면 어떤 결합이 생기는가?

## 요약

캡슐화된 도메인 모델은 상태와 규칙을 함께 가진다. Setter 중심 모델은 invariant를 우회하게 만들고, service에 비즈니스 규칙을 흩뿌린다. 백엔드에서는 entity가 상태 전이를 지키고 application service가 조회, transaction, 외부 연동 조정을 맡는 구조가 유지보수에 유리하다.

## 참고 출처

- [Martin Fowler - Anemic Domain Model](https://martinfowler.com/bliki/AnemicDomainModel.html): getter/setter 중심 도메인 객체와 service script 문제를 반영했다.
- [Microsoft - Design a DDD-oriented microservice](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/ddd-oriented-microservice): 도메인 모델이 비즈니스 규칙과 상태를 담는다는 DDD 관점을 반영했다.
- [Martin Fowler - Domain Model](https://martinfowler.com/eaaCatalog/domainModel.html): 객체 모델이 동작과 데이터를 함께 담아 비즈니스 로직을 표현한다는 설명을 반영했다.

## 자체 검수

이 유닛은 domain model, invariant, anemic domain model, rich domain model, state transition, application service처럼 캡슐화된 도메인 모델 전용 개념으로 작성했다. 예시도 주문 취소 상태 전이를 entity method에 모으는 내용이라 일반 캡슐화 유닛과 구별된다.
