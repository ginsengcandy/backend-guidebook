# 의존성 역전

## 학습 목표

- 의존성 역전 원칙이 고수준 정책을 저수준 세부사항으로부터 보호하는 원칙임을 설명할 수 있다.
- Dependency Inversion, Dependency Injection, Inversion of Control의 차이를 구분할 수 있다.
- 백엔드에서 외부 API, DB, 메시지 브로커 의존성을 포트와 어댑터로 분리할 수 있다.

## 핵심 개념

의존성 역전 원칙(DIP)은 고수준 모듈과 저수준 모듈이 모두 추상화에 의존해야 한다는 원칙이다. 주문 생성 use case는 "결제를 승인한다"는 정책에 집중해야지, 특정 PG사의 URL, request signature, HTTP timeout 구현에 직접 묶이면 안 된다.

고수준 모듈은 비즈니스 정책을 담는다. 저수준 모듈은 DB driver, HTTP client, Redis client, file system 같은 기술 세부사항을 담는다. 의존성 역전은 비즈니스 정책이 기술 세부사항의 변경 때문에 흔들리지 않도록 방향을 바꾼다.

Dependency Injection은 DIP를 구현하는 방법 중 하나다. 객체가 직접 `new KakaoSmsClient()`를 만들지 않고 생성자나 framework를 통해 `SmsSender` 구현체를 주입받는다. IoC container는 객체 생성과 연결을 대신 관리한다.

## 동작 원리

전통적인 흐름에서는 `OrderService -> KakaoPayClient`처럼 service가 구체 client에 의존한다. 의존성 역전을 적용하면 `OrderService -> PaymentGateway <- KakaoPayAdapter` 구조가 된다. 화살표는 둘 다 추상화인 `PaymentGateway`를 향한다.

이 구조에서 interface는 무조건 저수준 adapter 패키지에 두는 것이 아니라 고수준 정책이 필요로 하는 언어로 정의하는 편이 좋다. `PaymentGateway.approve(OrderPaymentRequest)`는 주문 도메인의 요구를 표현하고, adapter가 PG사 API 형식으로 변환한다.

테스트에서는 fake adapter를 주입한다. 외부 API timeout, 승인 실패, 중복 승인 같은 상황을 네트워크 없이 재현할 수 있다. 이는 DIP의 실용적 장점이다.

## 백엔드 실무 연결

외부 PG사를 교체할 때 의존성 역전이 되어 있으면 adapter와 configuration 변경이 중심이 된다. 반대로 service 곳곳에 PG사 DTO와 error code가 퍼져 있으면 비즈니스 코드 전체가 수정 대상이 된다.

DB 접근도 마찬가지다. Domain service가 JPA `EntityManager` 세부사항에 직접 묶이면 persistence 전략 변경이 어렵다. Repository interface가 domain/use case 언어로 정의되고 infrastructure가 구현하면 변경 영향이 줄어든다.

메시지 발행도 `KafkaTemplate`을 도메인 코드가 직접 호출하기보다 `OrderEventPublisher` 같은 포트를 두면 테스트와 기술 교체가 쉬워진다.

## 예시

```java
interface PaymentGateway {
    PaymentApproval approve(PaymentCommand command);
}

final class OrderPaymentService {
    private final PaymentGateway paymentGateway;

    OrderPaymentService(PaymentGateway paymentGateway) {
        this.paymentGateway = paymentGateway;
    }

    void pay(Order order) {
        PaymentApproval approval = paymentGateway.approve(PaymentCommand.from(order));
        order.markPaid(approval.approvedAt());
    }
}
```

주문 서비스는 결제 승인이라는 추상 계약에만 의존한다. PG사별 HTTP 서명, endpoint, retry 정책은 adapter 구현으로 밀려난다.

## 흔한 실수

- 인터페이스를 만들었지만 메서드가 외부 API 언어 그대로다.
  ```java
  interface PaymentGateway {
      PgResponse callPgApprove(PgRequest request);
  }
  ```
- Service 내부에서 구현체를 직접 생성한다.
  ```java
  PaymentGateway gateway = new KakaoPayGateway();
  ```
- DI만 쓰면 DIP를 지켰다고 생각한다.
  ```java
  OrderService(KakaoPayGateway gateway) { } // 주입받아도 구체 타입 의존
  ```

## 체크 질문

1. 고수준 모듈과 저수준 모듈은 각각 어떤 종류의 코드를 의미하는가?
2. Dependency Injection이 DIP의 필요조건이지만 충분조건은 아닌 이유는 무엇인가?
3. 포트 인터페이스는 외부 API 언어와 도메인 언어 중 어느 쪽에 가까워야 하는가?
4. 의존성 역전이 테스트 가능성을 높이는 이유는 무엇인가?

## 요약

의존성 역전은 비즈니스 정책이 기술 세부사항에 직접 의존하지 않도록 추상화 방향을 바꾸는 원칙이다. DI는 이를 구현하는 대표 방법이지만, 구체 타입을 주입받으면 여전히 DIP가 깨진다. 백엔드에서는 외부 API, DB, 메시징, 파일 저장소를 포트와 어댑터로 분리할 때 효과가 크다.

## 참고 출처

- [Dependency inversion principle - Wikipedia](https://en.wikipedia.org/wiki/Dependency_inversion_principle): 고수준/저수준 모듈이 추상화에 의존해야 한다는 원칙을 반영했다.
- [Martin Fowler - Inversion of Control Containers and the Dependency Injection pattern](https://martinfowler.com/articles/injection.html): DI와 IoC container의 차이와 주입 방식 설명을 반영했다.
- [SOLID - Wikipedia](https://en.wikipedia.org/wiki/SOLID): DIP가 SOLID의 한 원칙이며 "depend upon abstractions"라는 관점을 반영했다.

## 자체 검수

이 유닛은 DIP, DI, IoC, high-level module, low-level module, port, adapter, concrete dependency처럼 의존성 역전 전용 개념으로 구성했다. 예시도 PG adapter 분리를 다루므로 SOLID 전체 요약 유닛보다 의존 방향에 초점이 좁다.
