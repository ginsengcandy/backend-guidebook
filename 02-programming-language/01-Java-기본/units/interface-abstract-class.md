# 인터페이스와 추상 클래스

## 학습 목표

- interface와 abstract class의 목적과 제약을 비교할 수 있다.
- default method, static method, abstract method, template method를 설명할 수 있다.
- 백엔드 코드에서 외부 의존성 포트, 전략 객체, 공통 기반 클래스를 적절히 선택할 수 있다.

## 핵심 개념

인터페이스는 구현체가 제공해야 할 행위의 계약이다. Java 인터페이스는 abstract method뿐 아니라 default method와 static method도 가질 수 있다. 클래스는 여러 인터페이스를 구현할 수 있으므로 역할 조합에 적합하다.

추상 클래스는 직접 인스턴스화할 수 없고, 일부 구현과 상태를 하위 클래스에 공유할 수 있다. abstract method는 하위 클래스가 반드시 구현해야 하며, concrete method는 공통 흐름을 제공할 수 있다.

선택 기준은 "공통 상태/부분 구현이 필요한가"와 "여러 역할로 조합해야 하는가"다. 순수 계약과 대체 가능한 구현은 interface가 자연스럽고, 공통 생성자/필드/알고리즘 skeleton이 필요하면 abstract class가 맞을 수 있다.

## 동작 원리

인터페이스를 구현한 클래스는 계약 method를 제공해야 한다. 호출자는 구체 클래스가 아니라 인터페이스 타입에 의존할 수 있다. Spring DI에서도 `PaymentGateway` 인터페이스에 여러 구현체를 붙이고 profile이나 qualifier로 선택할 수 있다.

default method는 인터페이스 진화에 도움을 준다. 기존 구현체를 깨지 않고 새 method의 기본 구현을 추가할 수 있다. 하지만 default method에 많은 비즈니스 상태를 넣으면 인터페이스가 추상 클래스처럼 변한다.

추상 클래스는 template method pattern에 자주 쓰인다. 상위 클래스가 전체 처리 순서를 고정하고, 하위 클래스가 일부 단계만 구현한다. 다만 상속 기반 확장은 하위 클래스와 상위 클래스 결합이 강하다.

## 백엔드 실무 연결

외부 결제사, 문자 발송, 파일 저장소처럼 교체 가능한 의존성은 interface로 두기 좋다. 애플리케이션 service는 `SmsSender`에 의존하고, 운영에서는 실제 구현, 테스트에서는 fake 구현을 주입한다.

공통 audit field나 JPA base entity는 abstract class가 쓰일 수 있다. 하지만 공통 필드 재사용이 목적이라면 JPA mapping 방식과 equals/hashCode, 생성자 제약을 함께 확인해야 한다.

인터페이스는 테스트 가능성을 높인다. 외부 HTTP API를 직접 호출하는 class에 비즈니스 코드가 의존하면 테스트가 느리고 불안정하다. 포트 인터페이스를 두면 fake 구현으로 실패/timeout 사례를 쉽게 만들 수 있다.

## 예시

```java
interface SmsSender {
    void send(String phoneNumber, String message);
}

final class FakeSmsSender implements SmsSender {
    private final List<String> sent = new ArrayList<>();

    @Override
    public void send(String phoneNumber, String message) {
        sent.add(phoneNumber + ":" + message);
    }
}
```

비즈니스 코드는 `SmsSender` 계약에만 의존하므로 실제 문자 API 없이도 테스트할 수 있다.

## 흔한 실수

- 구현이 하나뿐인데 모든 클래스에 의미 없는 인터페이스를 만든다.
  ```java
  interface UserService { }
  class UserServiceImpl implements UserService { }
  ```
- 인터페이스 default method에 상태ful 비즈니스 흐름을 넣는다.
  ```java
  default void pay(Order order) { /* DB 접근까지 수행 */ }
  ```
- 공통 코드 재사용을 위해 깊은 추상 클래스 계층을 만든다.
  ```java
  abstract class BaseBaseController extends AbstractController { }
  ```

## 체크 질문

1. 인터페이스가 추상 클래스보다 역할 조합에 유리한 이유는 무엇인가?
2. default method는 어떤 호환성 문제를 줄일 수 있는가?
3. template method pattern은 추상 클래스와 어떻게 연결되는가?
4. 외부 API 의존성을 interface로 감싸면 테스트에 어떤 장점이 있는가?

## 요약

인터페이스는 대체 가능한 행위 계약을 표현하고, 추상 클래스는 공통 상태와 부분 구현을 공유한다. 백엔드에서는 외부 의존성, 전략, 포트에는 interface가 자주 맞고, 공통 algorithm skeleton이나 기반 상태에는 abstract class가 제한적으로 쓰인다.

## 참고 출처

- [Oracle Java Tutorial - Interfaces](https://docs.oracle.com/javase/tutorial/java/IandI/createinterface.html): interface 계약과 구현 방식을 반영했다.
- [Oracle Java Tutorial - Abstract Methods and Classes](https://docs.oracle.com/javase/tutorial/java/IandI/abstract.html): abstract class와 abstract method의 제약을 반영했다.
- [Oracle Java Tutorial - Default Methods](https://docs.oracle.com/javase/tutorial/java/IandI/defaultmethods.html): default method가 인터페이스 진화에 쓰이는 점을 반영했다.

## 자체 검수

이 유닛은 interface, abstract class, default method, abstract method, template method, port, fake implementation처럼 인터페이스/추상 클래스 선택에 특화된 내용으로 구성했다. 예시도 `SmsSender` 포트와 fake 구현이라 상속/캡슐화 일반론과 구별된다.
