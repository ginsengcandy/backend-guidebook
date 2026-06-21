# 상속, 다형성, 캡슐화

## 학습 목표

- 상속, 다형성, 캡슐화가 각각 해결하려는 문제를 설명할 수 있다.
- method overriding, dynamic dispatch, access modifier, composition을 구분할 수 있다.
- 백엔드 도메인 모델에서 상속 남용과 캡슐화 붕괴를 피할 수 있다.

## 핵심 개념

상속은 기존 클래스의 필드와 메서드를 하위 클래스가 물려받는 구조다. Java는 클래스 다중 상속을 허용하지 않고, 하나의 superclass만 상속할 수 있다. 상속은 "is-a" 관계를 표현할 수 있지만, 코드 재사용만을 위해 쓰면 계층이 쉽게 굳어진다.

다형성은 같은 타입으로 보이는 객체가 실제 런타임 타입에 따라 다른 동작을 수행하는 성질이다. 상위 타입 변수에 하위 타입 객체를 담고, override된 메서드를 호출하면 JVM은 실제 객체 타입의 메서드를 선택한다. 이것이 dynamic dispatch다.

캡슐화는 객체 내부 상태와 규칙을 외부에서 함부로 깨지 못하게 숨기는 것이다. 단순히 field를 private으로 두고 getter/setter를 만드는 것이 끝이 아니다. 상태 변경 규칙을 객체 내부 method로 모으고, 외부에는 의도가 드러나는 동작을 제공해야 한다.

## 동작 원리

`extends`로 상속하면 하위 클래스는 상위 클래스의 accessible member를 사용할 수 있다. 하위 클래스가 같은 signature의 메서드를 다시 정의하면 overriding이 일어난다. `@Override`는 컴파일러가 override 여부를 검증하게 해 실수를 줄인다.

다형성 호출은 컴파일 시점 타입과 런타임 타입이 다를 수 있다는 점에서 동작한다. `PaymentMethod method = new CardPayment()`일 때 `method.pay()`는 `CardPayment`의 override된 구현을 호출한다. 이 덕분에 호출자는 구체 클래스를 몰라도 같은 메시지를 보낼 수 있다.

캡슐화는 access modifier로 시작하지만, 불변성, 생성자 검증, 방어 복사, 의미 있는 method 이름으로 완성된다. `setStatus(OrderStatus.CANCELED)`보다 `cancel()`이 낫다. `cancel()` 안에서 결제 완료 여부, 배송 여부, 환불 상태를 함께 검사할 수 있기 때문이다.

## 백엔드 실무 연결

결제 수단처럼 공통 행위가 있고 구현이 다른 경우 다형성이 자연스럽다. 카드, 계좌이체, 포인트 결제가 모두 `PaymentProcessor`를 구현하면 주문 서비스는 구체 결제 방식보다 공통 계약에 의존한다.

JPA entity 상속은 DB schema와 query를 복잡하게 만들 수 있다. 단순 코드 재사용을 위해 entity inheritance를 쓰기보다 embedded value object나 composition을 먼저 검토한다.

캡슐화가 깨진 도메인 객체는 service layer에 비즈니스 규칙이 흩어진다. `order.setStatus`, `order.setPaidAt`, `order.setCanceledAt`을 여러 service가 직접 호출하면 상태 전이 규칙을 추적하기 어렵다.

## 예시

```java
interface PaymentProcessor {
    PaymentResult pay(Order order);
}

final class CardPaymentProcessor implements PaymentProcessor {
    @Override
    public PaymentResult pay(Order order) {
        return PaymentResult.approved(order.id());
    }
}

class Order {
    private OrderStatus status = OrderStatus.CREATED;

    void cancel() {
        if (status == OrderStatus.SHIPPED) {
            throw new IllegalStateException("shipped order cannot be canceled");
        }
        status = OrderStatus.CANCELED;
    }
}
```

결제는 인터페이스 다형성으로 확장하고, 주문 상태 변경은 `cancel()` 안에 캡슐화했다.

## 흔한 실수

- 코드 재사용만 보고 상속한다.
  ```java
  class Coupon extends Order { } // 쿠폰은 주문이 아니다.
  ```
- getter/setter만 만들고 캡슐화했다고 생각한다.
  ```java
  order.setStatus(CANCELED); // 취소 가능 여부 검사가 사라짐
  ```
- override 오타를 `@Override` 없이 놓친다.
  ```java
  public void proccess() { } // process()를 override하려던 오타
  ```

## 체크 질문

1. 상속의 "is-a" 관계가 깨지는 예시는 무엇인가?
2. Dynamic dispatch는 런타임 타입과 어떤 관계가 있는가?
3. 캡슐화가 getter/setter 자동 생성과 다른 이유는 무엇인가?
4. entity 상속보다 composition을 먼저 고려해야 하는 경우는 언제인가?

## 요약

상속은 타입 계층을 만들고, 다형성은 상위 타입으로 다양한 구현을 다루게 하며, 캡슐화는 객체 상태와 규칙을 보호한다. 백엔드에서는 상속보다 composition이 더 단순한 경우가 많고, 도메인 규칙은 setter가 아니라 의미 있는 method 안에 모아야 한다.

## 참고 출처

- [Oracle Java Tutorial - Inheritance](https://docs.oracle.com/javase/tutorial/java/IandI/subclasses.html): Java 상속과 superclass/subclass 관계를 반영했다.
- [Oracle Java Tutorial - Polymorphism](https://docs.oracle.com/javase/tutorial/java/IandI/polymorphism.html): 상위 타입 참조와 override 메서드 호출 설명을 반영했다.
- [Oracle Java Tutorial - Controlling Access](https://docs.oracle.com/javase/tutorial/java/javaOO/accesscontrol.html): access modifier와 encapsulation 설명을 반영했다.

## 자체 검수

이 유닛은 inheritance, polymorphism, overriding, dynamic dispatch, encapsulation, access modifier, composition처럼 객체지향 기본 특성 전용 용어로 작성했다. 흔한 실수도 잘못된 is-a 상속과 setter 남용이라 클래스 생성 자체를 설명하는 유닛과 다르다.
