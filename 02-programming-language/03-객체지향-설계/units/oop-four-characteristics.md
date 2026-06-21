# 객체지향 4대 특성

## 학습 목표

- 캡슐화, 상속, 다형성, 추상화가 각각 설계에서 어떤 역할을 하는지 설명할 수 있다.
- 네 특성을 문법 기능이 아니라 변경을 다루는 설계 도구로 이해한다.
- 백엔드 도메인 모델과 서비스 코드에서 객체지향 특성이 잘못 쓰이는 사례를 구분할 수 있다.

## 핵심 개념

캡슐화는 객체 내부 상태와 규칙을 외부에서 직접 깨지 못하게 보호하는 것이다. field를 private으로 두는 것만으로 끝나지 않는다. 주문 취소 규칙, 재고 차감 가능 조건, 쿠폰 적용 제한처럼 상태 변경의 전제 조건을 객체 method 안에 모아야 한다.

상속은 상위 타입의 특성을 하위 타입이 물려받는 관계다. "is-a" 관계가 명확하고 상위 타입의 계약을 하위 타입이 지킬 수 있을 때만 설계 도구가 된다. 코드 중복 제거만을 위해 상속하면 부모 변경이 자식 전체에 영향을 주는 강한 결합이 된다.

다형성은 같은 메시지를 받은 객체들이 각자의 방식으로 응답하는 성질이다. 결제 수단마다 `pay()` 구현이 다르지만 주문 서비스는 `PaymentMethod` 인터페이스에만 의존할 수 있다. 이때 호출자는 분기문 대신 협력 객체의 override된 동작을 사용한다.

추상화는 중요한 개념만 드러내고 세부 구현을 숨기는 것이다. 외부 문자 발송 API의 HTTP endpoint, 인증 방식, retry 세부사항을 `SmsSender`라는 추상 계약 뒤에 숨기면 비즈니스 코드는 "문자를 보낸다"는 의도에 집중한다.

## 동작 원리

객체지향 설계는 객체가 데이터를 들고 있고, 그 데이터를 바꾸는 행위도 함께 가진다는 생각에서 출발한다. 데이터와 절차가 분리되면 여러 service가 같은 field를 직접 바꾸며 규칙이 흩어진다. 캡슐화는 이 흩어짐을 줄인다.

상속과 다형성은 런타임 dispatch로 연결된다. 상위 타입 변수에 하위 객체를 넣고 method를 호출하면 실제 객체의 override method가 실행된다. 이 덕분에 `if (type == CARD)`, `if (type == POINT)` 같은 분기가 줄어든다.

추상화는 이름 짓기와 경계 설정에 의존한다. 너무 낮은 수준의 추상화는 구현 세부사항을 노출하고, 너무 높은 수준의 추상화는 아무 의미 없는 `Manager`, `Processor`, `Handler`가 된다. 좋은 추상화는 바뀌기 쉬운 세부사항을 숨기고 안정적인 의도를 드러낸다.

## 백엔드 실무 연결

주문 도메인에서 `order.setStatus(CANCELED)`를 외부 service가 직접 호출하면 캡슐화가 깨진다. `order.cancel()`은 배송 완료 여부, 결제 취소 필요 여부, 취소 시각 기록을 한곳에서 처리할 수 있다.

결제 수단, 할인 정책, 알림 채널은 다형성이 잘 맞는 예다. 구현이 늘어나도 기존 주문 흐름은 `PaymentPolicy`나 `NotificationSender` 계약에만 의존하게 만들 수 있다.

외부 API adapter는 추상화의 대표 사례다. service가 `KakaoSmsClient`에 직접 의존하면 공급사를 바꿀 때 비즈니스 코드가 흔들린다. `SmsSender` 인터페이스를 두면 변경 지점이 adapter로 좁아진다.

## 예시

```java
interface DiscountPolicy {
    Money discount(Order order);
}

final class FixedDiscountPolicy implements DiscountPolicy {
    public Money discount(Order order) {
        return Money.won(1000);
    }
}

final class Order {
    private OrderStatus status = OrderStatus.CREATED;

    void cancel() {
        if (status == OrderStatus.SHIPPED) {
            throw new IllegalStateException("배송 완료 주문은 취소할 수 없습니다.");
        }
        status = OrderStatus.CANCELED;
    }
}
```

`DiscountPolicy`는 다형성과 추상화를 사용하고, `Order.cancel()`은 상태 변경 규칙을 캡슐화한다.

## 흔한 실수

- 캡슐화를 getter/setter 생성으로 착각한다.
  ```java
  order.setStatus(OrderStatus.CANCELED);
  order.setCanceledAt(Instant.now());
  ```
- 코드 중복 제거만 보고 상속한다.
  ```java
  class AdminUser extends User { } // 역할인지 타입인지 불명확
  ```
- 다형성 대신 type code 분기만 계속 늘린다.
  ```java
  if (method.equals("CARD")) payCard();
  else if (method.equals("POINT")) payPoint();
  ```

## 체크 질문

1. 캡슐화가 private field와 setter보다 더 넓은 개념인 이유는 무엇인가?
2. 상속이 코드 재사용 도구로만 쓰이면 어떤 결합이 생기는가?
3. 다형성은 type code 분기를 어떻게 줄일 수 있는가?
4. 외부 API client를 추상화하면 백엔드 서비스 코드가 어떤 이익을 얻는가?

## 요약

객체지향 4대 특성은 문법 암기가 아니라 변경을 다루는 설계 도구다. 캡슐화는 규칙을 객체 내부에 모으고, 상속은 진짜 is-a 관계를 표현하며, 다형성은 구현별 분기를 계약 호출로 바꾸고, 추상화는 바뀌는 세부사항을 안정적인 의도 뒤에 숨긴다.

## 참고 출처

- [Oracle Java Tutorial - Object-Oriented Programming Concepts](https://docs.oracle.com/javase/tutorial/java/concepts/index.html): 객체, 클래스, 상속, 인터페이스, 패키지 등 Java OOP 기본 개념을 반영했다.
- [Oracle Java Tutorial - Polymorphism](https://docs.oracle.com/javase/tutorial/java/IandI/polymorphism.html): 상위 타입 참조와 override 기반 다형성 설명을 반영했다.
- [SOLID - Wikipedia](https://en.wikipedia.org/wiki/SOLID): 객체지향 설계 원칙이 이해 가능성, 유연성, 유지보수성을 목표로 한다는 배경을 반영했다.

## 자체 검수

이 유닛은 encapsulation, inheritance, polymorphism, abstraction, dynamic dispatch, type code 같은 객체지향 4대 특성 전용 개념으로 작성했다. 예시도 할인 정책 다형성과 주문 취소 캡슐화를 함께 보여주므로 SOLID나 DDD 세부 유닛에 그대로 붙이면 초점이 넓어진다.
