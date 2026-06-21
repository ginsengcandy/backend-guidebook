# 역할과 책임 분리

## 학습 목표

- 역할, 책임, 협력의 관점으로 객체를 설계할 수 있다.
- Controller, application service, domain object, repository, adapter의 책임을 구분할 수 있다.
- 백엔드 코드에서 god class, manager class, procedural transaction script를 줄일 수 있다.

## 핵심 개념

역할은 객체가 협력 안에서 수행하는 자리이고, 책임은 그 역할이 알아야 하거나 해야 하는 일이다. 객체지향 설계는 "어떤 데이터가 있는가"보다 "누가 이 결정을 내려야 하는가"를 묻는 쪽에 가깝다.

책임은 정보 전문가에게 두는 편이 좋다. 주문 취소 가능 여부는 주문 상태를 가장 잘 아는 `Order`가 판단하고, HTTP status 변환은 HTTP를 아는 controller/advice가 담당한다. 책임이 엉뚱한 곳에 있으면 필요한 데이터를 getter로 끌어와 판단하는 코드가 늘어난다.

협력은 여러 객체가 메시지를 주고받아 use case를 완성하는 과정이다. Application service는 협력을 조정하고, domain object는 규칙을 실행하며, repository는 영속화, adapter는 외부 시스템 변환을 맡는다.

## 동작 원리

책임을 분리할 때는 변경 이유를 본다. HTTP request mapping 변경, 주문 취소 정책 변경, DB schema 변경, PG사 API 변경은 서로 다른 이유로 바뀐다. 이들을 한 class에 넣으면 하나의 변경이 다른 영역을 건드린다.

Controller는 HTTP layer의 책임을 가진다. request DTO binding, 인증 principal 전달, response status 선택 정도가 핵심이다. 비즈니스 규칙이 controller에 들어가면 같은 규칙을 batch나 message consumer에서 재사용하기 어렵다.

Repository는 collection처럼 domain object를 저장/조회하는 책임에 집중한다. 복잡한 비즈니스 판단을 repository query 이름에 숨기면 domain rule이 SQL에 파묻힌다. Query 최적화는 필요하지만 책임의 중심을 잃지 않아야 한다.

## 백엔드 실무 연결

`OrderManager`가 주문 생성, 결제, 재고, 배송, 알림, 통계를 모두 처리하면 god class가 된다. 장애가 나면 어디를 고쳐야 할지 어렵고, 테스트 fixture도 거대해진다.

Use case 단위 application service는 유용하다. `CancelOrderService`는 주문 조회, 권한 확인, `order.cancel()`, 환불 요청, 이벤트 발행을 조정한다. 하지만 취소 가능 규칙 자체는 `Order`가 가진다.

Message consumer도 controller와 비슷한 entry point다. Kafka consumer 안에 도메인 규칙을 직접 넣지 말고 application service를 호출하게 하면 HTTP와 message 경로가 같은 use case를 공유할 수 있다.

## 예시

```java
final class CancelOrderService {
    private final OrderRepository orderRepository;
    private final RefundRequester refundRequester;

    void cancel(long orderId, UserId requester, Instant now) {
        Order order = orderRepository.getById(orderId);
        order.assertCancelableBy(requester);
        order.cancel(now);
        refundRequester.requestRefund(order.paymentId());
    }
}
```

Application service는 협력을 조정한다. 권한과 취소 규칙은 domain method로 위임하고, 외부 환불 요청은 port를 통해 수행한다.

## 흔한 실수

- Controller에 비즈니스 규칙을 넣는다.
  ```java
  if (order.getStatus() == SHIPPED) return ResponseEntity.badRequest().build();
  ```
- 모든 일을 `Manager` 하나에 모은다.
  ```java
  class OrderManager { void pay(); void ship(); void refund(); void exportCsv(); }
  ```
- Repository에 도메인 결정을 숨긴다.
  ```java
  boolean existsCancelableOrderByIdAndUserId(...);
  ```

## 체크 질문

1. 역할과 책임을 데이터 소유가 아니라 협력 관점으로 봐야 하는 이유는 무엇인가?
2. Controller와 application service의 책임은 어떻게 다른가?
3. God class가 테스트와 변경에 불리한 이유는 무엇인가?
4. Message consumer가 application service를 호출하게 하면 어떤 재사용 이점이 있는가?

## 요약

역할과 책임 분리는 객체가 협력 안에서 무엇을 알아야 하고 무엇을 해야 하는지 정하는 설계 작업이다. HTTP, use case 조정, 도메인 규칙, 영속화, 외부 연동은 서로 다른 책임이다. 백엔드에서는 controller, application service, domain object, repository, adapter의 경계를 분명히 할수록 변경과 테스트가 쉬워진다.

## 참고 출처

- [Responsibility-driven design - Wikipedia](https://en.wikipedia.org/wiki/Responsibility-driven_design): 객체를 책임과 협력 관점으로 설계하는 접근을 반영했다.
- [Martin Fowler - Service Layer](https://martinfowler.com/eaaCatalog/serviceLayer.html): application boundary와 use case 조정 계층 개념을 반영했다.
- [Single-responsibility principle - Wikipedia](https://en.wikipedia.org/wiki/Single-responsibility_principle): 변경 이유와 actor를 기준으로 책임을 나누는 관점을 반영했다.

## 자체 검수

이 유닛은 role, responsibility, collaboration, controller, application service, repository, adapter, god class처럼 역할/책임 분리에 특화된 용어로 구성했다. 예시도 주문 취소 use case의 협력 조정이라 도메인 모델 캡슐화나 SOLID 원칙 설명과 초점이 다르다.
