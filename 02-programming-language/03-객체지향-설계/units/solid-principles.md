# SOLID 원칙

## 학습 목표

- SRP, OCP, LSP, ISP, DIP의 의미를 백엔드 코드 예시로 설명할 수 있다.
- SOLID를 규칙 암기가 아니라 변경 비용을 낮추는 판단 기준으로 사용할 수 있다.
- 원칙을 과도하게 적용해 불필요한 추상화를 만드는 실수를 피할 수 있다.

## 핵심 개념

SOLID는 객체지향 설계에서 이해 가능하고 유연하며 유지보수하기 쉬운 코드를 만들기 위한 다섯 원칙의 묶음이다. Robert C. Martin의 설계 원칙에서 유래했고, 단일 책임, 개방 폐쇄, 리스코프 치환, 인터페이스 분리, 의존성 역전을 포함한다.

SRP는 한 모듈이 하나의 actor 또는 변경 이유에 책임져야 한다는 원칙이다. 주문 금액 계산과 PDF 영수증 출력은 바뀌는 이유가 다르므로 같은 class에 묶이면 한쪽 변경이 다른 쪽을 깨뜨릴 위험이 커진다.

OCP는 확장에는 열려 있고 수정에는 닫혀 있어야 한다는 원칙이다. 할인 정책이 늘 때 기존 주문 계산 코드를 계속 수정하기보다 `DiscountPolicy` 구현체를 추가하는 방식이 더 안정적이다.

LSP는 하위 타입이 상위 타입을 대체해도 프로그램의 올바른 동작이 깨지지 않아야 한다는 원칙이다. `Bird.fly()`를 상위 타입 계약으로 두고 `Penguin`이 예외를 던진다면 치환 가능성이 깨진다.

ISP는 클라이언트가 사용하지 않는 method에 의존하도록 강요받지 않아야 한다는 원칙이다. `MultiFunctionPrinter` 하나에 print, fax, scan, staple을 모두 넣으면 단순 프린터 구현도 불필요한 method를 떠안는다.

DIP는 고수준 정책이 저수준 구현에 직접 의존하지 말고 추상화에 의존해야 한다는 원칙이다. 주문 서비스가 특정 PG사의 HTTP client가 아니라 `PaymentGateway` 계약에 의존하면 결제사 변경의 영향이 줄어든다.

## 동작 원리

SOLID는 함께 작동한다. SRP는 변경 이유를 나누고, OCP는 새 요구사항을 새 구현으로 확장하게 하며, LSP는 그 구현들이 기존 계약을 깨지 않게 하고, ISP는 계약을 작게 유지하며, DIP는 고수준 정책이 세부 구현에 끌려가지 않게 한다.

원칙은 무조건 class 수를 늘리라는 뜻이 아니다. 변경 가능성이 낮고 구현이 하나뿐인 작은 코드에 인터페이스와 추상 클래스를 과도하게 넣으면 이해 비용이 올라간다. 원칙은 실제 변경 압력과 테스트 필요성, 배포 경계를 보고 적용한다.

SOLID 위반은 보통 냄새로 드러난다. 한 class가 validation, DB 접근, 외부 API 호출, 응답 포맷팅을 모두 하면 SRP 위반 가능성이 높다. switch가 타입마다 계속 늘어나면 OCP 위반 가능성이 있다. 빈 method나 `UnsupportedOperationException`이 많으면 ISP/LSP를 의심한다.

## 백엔드 실무 연결

결제, 배송, 알림, 할인은 요구사항이 자주 바뀌므로 SOLID의 효과가 크다. 예를 들어 배송사별 운임 계산을 interface로 분리하면 새 배송사를 추가할 때 기존 주문 service의 변경이 줄어든다.

Controller가 요청 검증, transaction, domain rule, entity mapping, response formatting을 모두 하면 테스트가 어려워진다. SRP에 따라 controller는 HTTP 입출력, service는 use case 조정, domain은 규칙 처리로 나누는 것이 유지보수에 좋다.

DIP는 테스트에도 직접 연결된다. 외부 API 구현 대신 fake `PaymentGateway`를 주입하면 결제 성공, 실패, timeout을 빠르게 테스트할 수 있다.

## 예시

```java
interface ShippingFeePolicy {
    Money calculate(Order order);
}

final class CjShippingFeePolicy implements ShippingFeePolicy {
    public Money calculate(Order order) {
        return order.totalWeight() > 10 ? Money.won(5000) : Money.won(3000);
    }
}

final class OrderService {
    private final ShippingFeePolicy shippingFeePolicy;

    OrderService(ShippingFeePolicy shippingFeePolicy) {
        this.shippingFeePolicy = shippingFeePolicy;
    }
}
```

새 운임 정책은 `ShippingFeePolicy` 구현을 추가해 확장할 수 있고, 주문 서비스는 구체 배송사 계산식에 직접 의존하지 않는다.

## 흔한 실수

- SRP를 "메서드가 하나"라는 뜻으로 오해한다.
  ```java
  class OrderManager {
      void handle() { validate(); save(); sendEmail(); renderPdf(); }
  }
  ```
- OCP를 위해 모든 곳에 인터페이스를 만든다.
  ```java
  interface UserNameFormatter { String format(String name); } // 변경 축이 없음
  ```
- LSP를 깨는 하위 타입을 만든다.
  ```java
  class ReadOnlyRepository extends Repository {
      void save(Entity e) { throw new UnsupportedOperationException(); }
  }
  ```

## 체크 질문

1. SRP에서 "하나의 책임"은 method 개수보다 무엇과 더 관련이 있는가?
2. OCP는 switch 분기 증가를 어떤 방식으로 줄일 수 있는가?
3. LSP 위반이 런타임 예외로 드러나는 대표 사례는 무엇인가?
4. ISP와 DIP는 인터페이스 설계에서 어떻게 함께 작동하는가?

## 요약

SOLID는 변경 이유를 나누고, 계약을 작게 유지하며, 구체 구현보다 추상화에 의존하게 만드는 설계 원칙 묶음이다. 백엔드에서는 결제, 배송, 알림, 할인처럼 변경이 잦은 영역에 특히 효과적이다. 단, 변경 압력이 없는 코드에 과도한 추상화를 넣으면 오히려 이해 비용이 증가한다.

## 참고 출처

- [SOLID - Wikipedia](https://en.wikipedia.org/wiki/SOLID): SOLID 다섯 원칙과 Robert C. Martin 유래를 반영했다.
- [Single-responsibility principle - Wikipedia](https://en.wikipedia.org/wiki/Single-responsibility_principle): 책임을 actor 또는 변경 이유로 해석하는 설명을 SRP 문단에 반영했다.
- [Interface segregation principle - Wikipedia](https://en.wikipedia.org/wiki/Interface_segregation_principle): 클라이언트별 작은 인터페이스와 fat interface 문제를 ISP 설명에 반영했다.

## 자체 검수

이 유닛은 SRP, OCP, LSP, ISP, DIP, actor, fat interface, substitution처럼 SOLID 원칙 자체에 집중했다. 예시도 배송 운임 정책 확장과 의존 추상화를 보여주므로 의존성 역전 단독 유닛보다 다섯 원칙 전체의 관계를 다룬다.
