# DI

## 학습 목표

- DI가 객체가 필요한 의존성을 외부에서 주입받는 설계 방식임을 설명할 수 있다.
- 생성자 주입, setter 주입, field 주입의 차이를 이해한다.
- 백엔드에서 테스트 가능하고 불변 의존성을 가진 Spring Bean을 작성할 수 있다.

## 핵심 개념

DI(Dependency Injection)는 객체가 사용할 의존 객체를 직접 생성하지 않고 외부에서 전달받는 방식이다. Spring 공식 문서는 constructor-based DI와 setter-based DI를 주요 방식으로 설명한다.

생성자 주입은 필수 의존성을 객체 생성 시점에 받는다. 필드를 `final`로 둘 수 있고, 누락된 의존성이 있으면 Bean 생성이 실패하므로 안전하다.

Setter 주입은 선택 의존성이나 나중에 바뀔 수 있는 설정에 사용할 수 있다. 하지만 필수 의존성을 setter로 받으면 객체가 불완전한 상태로 만들어질 수 있다.

Field 주입은 코드가 짧지만 테스트에서 직접 생성하기 어렵고, final을 쓸 수 없으며, 의존성이 숨겨진다. Spring 권장 방식에서는 생성자 주입이 일반적으로 선호된다.

## 동작 원리

Spring은 Bean 생성 시 생성자 파라미터 타입을 보고 후보 Bean을 찾는다. 후보가 하나면 주입하고, 여러 개면 `@Qualifier`, `@Primary`, Bean 이름 등을 사용해 결정한다.

DI는 interface와 함께 쓰면 효과가 커진다. `OrderService`가 `PaymentGateway`에 의존하면 운영에서는 실제 PG adapter, 테스트에서는 fake adapter를 넣을 수 있다.

순환 의존성은 DI 설계 냄새다. A가 B를 필요로 하고 B가 A를 필요로 하면 책임이 뒤엉킨 것일 수 있다. setter/lazy로 억지 해결하기보다 역할 분리를 검토한다.

## 백엔드 실무 연결

Service Bean은 보통 stateless하게 만들고 필요한 repository/client를 생성자로 주입받는다. 이렇게 하면 요청 간 공유 mutable state 위험이 줄고 테스트 fixture가 명확하다.

여러 구현체가 있는 경우 qualifier를 사용한다. 예를 들어 `SmsSender`가 실제 문자, mock, no-op 구현을 가질 수 있다. 환경별 Bean 선택은 profile/condition과 함께 설계한다.

DI를 쓰면서도 구체 구현 타입에 의존하면 교체성이 떨어진다. `KakaoPayClient`가 아니라 `PaymentGateway` 같은 application port에 의존하는 것이 좋다.

## 예시

```java
@Service
class SignupService {
    private final UserRepository userRepository;
    private final EmailSender emailSender;

    SignupService(UserRepository userRepository, EmailSender emailSender) {
        this.userRepository = userRepository;
        this.emailSender = emailSender;
    }
}
```

필수 의존성이 생성자에 드러나고 필드를 final로 둘 수 있다. 테스트에서는 fake `EmailSender`를 넣어 직접 생성할 수 있다.

## 흔한 실수

- Field injection으로 의존성을 숨긴다.
  ```java
  @Autowired
  private UserRepository userRepository;
  ```
- 구체 구현체에 직접 의존한다.
  ```java
  SignupService(SendGridEmailSender sender) { }
  ```
- 순환 의존성을 lazy로 덮는다.
  ```java
  A(@Lazy B b) { }
  ```

## 체크 질문

1. 생성자 주입이 필수 의존성에 적합한 이유는 무엇인가?
2. Field injection이 테스트와 불변성에 불리한 이유는 무엇인가?
3. 후보 Bean이 여러 개일 때 Spring은 어떤 정보를 사용해 주입 대상을 고르는가?
4. 순환 의존성이 설계 냄새일 수 있는 이유는 무엇인가?

## 요약

DI는 객체가 의존성을 외부에서 받게 해 결합을 낮추고 테스트를 쉽게 한다. Spring에서는 생성자 주입이 필수 의존성에 가장 명확하며, setter 주입은 선택 의존성에 제한적으로 쓴다. Field injection과 구체 타입 의존, 순환 의존성은 유지보수성을 떨어뜨릴 수 있다.

## 참고 출처

- [Spring Framework Reference - Dependency Injection](https://docs.spring.io/spring-framework/reference/core/beans/dependencies/factory-collaborators.html): constructor/setter DI와 dependency resolution 설명을 반영했다.
- [Spring Framework Reference - Fine-tuning Annotation-based Autowiring](https://docs.spring.io/spring-framework/reference/core/beans/annotation-config/autowired-qualifiers.html): `@Qualifier`, 후보 Bean 선택 방식을 반영했다.
- [Martin Fowler - Dependency Injection](https://martinfowler.com/articles/injection.html): DI 패턴의 목적과 주입 방식 설명을 반영했다.

## 자체 검수

이 유닛은 dependency injection, constructor injection, setter injection, field injection, qualifier, circular dependency처럼 DI 전용 개념으로 구성했다. 예시도 생성자 주입 service라 IoC의 제어권 역전 설명과 구별된다.
