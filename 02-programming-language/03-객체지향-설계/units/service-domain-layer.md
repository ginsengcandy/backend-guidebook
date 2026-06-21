# 서비스 계층과 도메인 계층 구분

## 학습 목표

- 서비스 계층과 도메인 계층이 각각 use case 조정과 비즈니스 규칙 실행을 담당한다는 점을 설명할 수 있다.
- Application service, domain service, domain object, repository, adapter의 경계를 구분할 수 있다.
- 백엔드에서 transaction script와 anemic model 사이의 균형을 잡을 수 있다.

## 핵심 개념

서비스 계층은 애플리케이션의 use case 경계를 표현한다. 주문 취소, 회원 가입, 결제 승인, 배송 시작 같은 작업을 시작하고 transaction, 권한 확인, repository 조회, 외부 포트 호출, event 발행을 조정한다.

도메인 계층은 핵심 비즈니스 규칙을 담는다. 주문이 취소 가능한지, 쿠폰이 적용 가능한지, 포인트가 충분한지 같은 판단은 domain object나 domain service가 수행한다. 이 규칙은 HTTP controller나 DB query에 묻히면 재사용과 테스트가 어려워진다.

Martin Fowler의 Service Layer는 애플리케이션 boundary를 정의하고 사용 가능한 operations를 조정한다는 관점이다. Microsoft DDD 자료도 domain model과 application layer를 나눠 use case orchestration과 domain rule을 분리한다. 이 유닛은 그 구분을 Spring 백엔드 계층 설계에 반영했다.

## 동작 원리

Application service는 얇지만 빈약하지 않아야 한다. 얇다는 것은 규칙을 직접 계산하지 않고 domain object에 위임한다는 뜻이지, 아무 책임이 없다는 뜻이 아니다. transaction 시작, command 해석, repository 호출, event 발행 순서를 조정한다.

Domain object는 자기 상태와 관련된 규칙을 수행한다. 여러 aggregate를 넘나드는 규칙이나 특정 entity에 넣기 어려운 순수 도메인 계산은 domain service로 분리할 수 있다. 단, domain service가 repository와 외부 API를 모두 끌어안으면 application service와 구분이 흐려진다.

Repository는 domain object를 저장하고 조회하는 abstraction이다. Adapter는 외부 시스템과 통신한다. Application service는 이 둘을 조합하지만, domain object는 가능하면 infrastructure 세부사항을 모르게 둔다.

## 백엔드 실무 연결

Spring에서 `@Service`가 붙었다고 모두 같은 책임은 아니다. `CancelOrderUseCase` 같은 application service와 `PricingService` 같은 domain service는 이름과 의존성 방향이 달라야 한다.

Transaction boundary는 보통 application service에 둔다. `@Transactional` method 안에서 entity를 조회하고 domain method를 호출한 뒤 저장한다. Domain object 안에서 transaction을 시작하지 않는다.

도메인 규칙을 SQL `where` 조건에만 넣으면 다른 경로에서 같은 규칙을 재사용하기 어렵다. Query 최적화를 위해 DB filtering을 하더라도 최종 invariant는 domain method에서 한 번 더 지키는 편이 안전하다.

## 예시

```java
final class CancelOrderService {
    @Transactional
    public void cancel(CancelOrderCommand command) {
        Order order = orderRepository.getById(command.orderId());
        order.cancel(command.requesterId(), clock.instant());
        eventPublisher.publish(OrderCanceled.from(order));
    }
}

final class Order {
    void cancel(UserId requesterId, Instant now) {
        assertOwner(requesterId);
        assertNotShipped();
        this.status = OrderStatus.CANCELED;
        this.canceledAt = now;
    }
}
```

서비스 계층은 transaction과 orchestration을 맡고, 도메인 계층은 취소 규칙과 상태 변경을 맡는다.

## 흔한 실수

- Application service가 모든 도메인 규칙을 직접 계산한다.
  ```java
  if (order.getStatus() != SHIPPED) order.setStatus(CANCELED);
  ```
- Domain object가 외부 adapter를 직접 호출한다.
  ```java
  void cancel() { paymentClient.refund(paymentId); }
  ```
- `@Service` 이름만 보고 계층 책임을 구분하지 않는다.
  ```java
  @Service class OrderService { /* controller, domain, repository 책임이 섞임 */ }
  ```

## 체크 질문

1. Application service와 domain object의 책임은 어떻게 다른가?
2. Transaction boundary를 domain object 안에 두지 않는 이유는 무엇인가?
3. Domain service는 어떤 경우에 필요하며, 남용하면 어떤 문제가 생기는가?
4. SQL filtering과 domain invariant 검증은 어떻게 함께 사용할 수 있는가?

## 요약

서비스 계층은 use case orchestration과 transaction boundary를 담당하고, 도메인 계층은 비즈니스 규칙과 상태 전이를 담당한다. Application service가 규칙을 모두 계산하면 anemic model이 되고, domain object가 외부 adapter를 직접 호출하면 infrastructure 결합이 생긴다. 좋은 분리는 얇은 application service와 규칙을 가진 domain model의 균형이다.

## 참고 출처

- [Martin Fowler - Service Layer](https://martinfowler.com/eaaCatalog/serviceLayer.html): 서비스 계층이 애플리케이션 boundary와 operations coordination을 담당한다는 설명을 반영했다.
- [Martin Fowler - Domain Model](https://martinfowler.com/eaaCatalog/domainModel.html): 도메인 모델이 데이터와 동작을 함께 담아 비즈니스 로직을 표현한다는 설명을 반영했다.
- [Microsoft - Design a DDD-oriented microservice](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/ddd-oriented-microservice): application layer와 domain layer 분리 관점을 반영했다.

## 자체 검수

이 유닛은 application service, domain layer, domain service, transaction boundary, orchestration, repository, adapter처럼 서비스/도메인 계층 구분에 특화되어 있다. 예시도 주문 취소 use case에서 service와 entity 책임을 나눠 보여주므로 역할/책임 일반 유닛보다 계층 경계에 집중한다.
