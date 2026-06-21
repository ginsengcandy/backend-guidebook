# IoC

## 학습 목표

- IoC가 객체 생성과 의존 연결의 제어권을 애플리케이션 코드에서 컨테이너로 옮기는 개념임을 설명할 수 있다.
- Spring IoC Container, BeanFactory, ApplicationContext의 관계를 이해한다.
- 백엔드에서 직접 `new`로 객체 그래프를 조립하는 코드와 Spring 컨테이너 기반 코드를 비교할 수 있다.

## 핵심 개념

IoC(Inversion of Control)는 제어의 역전이다. 객체가 필요한 의존성을 직접 만들고 연결하는 대신, 외부 컨테이너가 객체 생성과 의존성 연결을 담당한다. Spring 공식 문서는 IoC container가 configuration metadata를 읽고 객체를 instantiate, configure, assemble한다고 설명한다.

Spring에서 컨테이너가 관리하는 객체를 Bean이라고 한다. 컨테이너는 Bean definition을 바탕으로 Bean을 만들고, 필요한 의존성을 주입하고, lifecycle callback을 호출한다.

IoC의 목적은 객체 생성 책임을 분리해 비즈니스 코드가 의존 객체 생성 방식에 덜 묶이게 하는 것이다. 주문 서비스는 어떤 구현체가 들어오는지보다 `PaymentGateway` 계약으로 결제를 요청하는 데 집중한다.

## 동작 원리

Spring 애플리케이션이 시작되면 컨테이너는 설정 클래스, 컴포넌트 스캔, XML 등에서 Bean definition을 수집한다. 그 뒤 singleton Bean을 생성하고 의존 관계를 해석한다.

개발자가 `new OrderService(new PgClient())`를 직접 호출하지 않아도, 컨테이너는 생성자 파라미터 타입을 보고 적절한 Bean을 찾아 넣는다. 이렇게 객체 그래프 생성의 제어 흐름이 뒤집힌다.

IoC는 DI를 포함하는 더 넓은 개념이다. DI는 의존 객체를 주입하는 구체 방식이고, IoC는 제어 흐름이 프레임워크/컨테이너로 넘어가는 구조 전반을 말한다.

## 백엔드 실무 연결

테스트에서 IoC의 장점이 크다. `PaymentGateway`를 fake Bean으로 대체하면 주문 서비스 테스트가 실제 PG사 HTTP API에 의존하지 않는다.

운영 설정에서도 IoC가 쓰인다. profile이나 condition에 따라 Redis 기반 세션 저장소와 in-memory fake 저장소를 다른 Bean으로 등록할 수 있다.

반대로 컨테이너가 모든 것을 해결한다고 생각하면 Bean wiring 오류가 런타임 시작 시점에 발생한다. 순환 의존성, 중복 Bean, 누락 Bean은 애플리케이션 부팅 실패로 드러난다.

## 예시

```java
@Service
class OrderService {
    private final PaymentGateway paymentGateway;

    OrderService(PaymentGateway paymentGateway) {
        this.paymentGateway = paymentGateway;
    }
}
```

`OrderService`는 `PaymentGateway` 구현체를 직접 만들지 않는다. Spring 컨테이너가 생성자에 적절한 Bean을 주입한다.

## 흔한 실수

- Service 안에서 구현체를 직접 생성한다.
  ```java
  private final PaymentGateway gateway = new KakaoPaymentGateway();
  ```
- IoC와 DI를 완전히 같은 말로 쓴다.
  ```text
  IoC는 제어권 역전, DI는 의존성 주입 방식이다.
  ```
- 모든 객체를 Bean으로 만들려고 한다.
  ```java
  @Component
  class OrderLine { } // 도메인 값 객체까지 컨테이너 관리
  ```

## 체크 질문

1. IoC에서 "제어권"은 구체적으로 무엇의 제어권인가?
2. Spring 컨테이너가 Bean definition을 사용하는 이유는 무엇인가?
3. DI는 IoC와 어떤 관계인가?
4. 도메인 값 객체를 Bean으로 만들 필요가 없는 이유는 무엇인가?

## 요약

IoC는 객체 생성과 의존 연결의 제어권을 컨테이너에 맡기는 구조다. Spring IoC Container는 Bean definition을 읽어 객체를 만들고 조립한다. 백엔드에서는 외부 의존성 교체, 테스트, 환경별 설정에 유용하지만 모든 객체를 Bean으로 만들 필요는 없다.

## 참고 출처

- [Spring Framework Reference - The IoC Container](https://docs.spring.io/spring-framework/reference/core/beans.html): Spring IoC container가 객체를 instantiate/configure/assemble한다는 설명을 반영했다.
- [Spring Framework Reference - Bean Overview](https://docs.spring.io/spring-framework/reference/core/beans/definition.html): Bean definition과 컨테이너 관리 객체 개념을 반영했다.
- [Martin Fowler - Inversion of Control Containers and Dependency Injection](https://martinfowler.com/articles/injection.html): IoC와 DI의 관계를 설명하는 배경으로 반영했다.

## 자체 검수

이 유닛은 IoC, Spring container, Bean definition, control inversion, 객체 그래프 조립처럼 IoC 전용 개념으로 구성했다. 예시도 Spring이 생성자 의존성을 주입하는 구조라 DI 세부 유닛보다 제어권 역전에 초점을 둔다.
