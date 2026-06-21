# ApplicationContext

## 학습 목표

- ApplicationContext가 Spring Bean factory 기능과 애플리케이션 서비스 기능을 제공하는 컨테이너임을 설명할 수 있다.
- BeanFactory, Environment, ResourceLoader, ApplicationEventPublisher의 관계를 이해한다.
- 백엔드에서 ApplicationContext를 직접 사용하는 경우와 피해야 하는 경우를 구분할 수 있다.

## 핵심 개념

ApplicationContext는 Spring의 중심 컨테이너 인터페이스다. BeanFactory 기능을 포함하고, 메시지 처리, 이벤트 발행, 리소스 로딩, Environment 접근 같은 애플리케이션 기능을 제공한다.

BeanFactory는 Bean 생성과 조회의 기본 기능을 제공한다. ApplicationContext는 그 위에 enterprise application에 필요한 부가 기능을 더한 컨테이너다.

Spring Boot 애플리케이션은 보통 `SpringApplication.run(...)`으로 ApplicationContext를 생성한다. 이 context 안에 자동 설정 Bean, 사용자 Bean, infrastructure Bean이 함께 등록된다.

## 동작 원리

ApplicationContext는 설정 정보를 읽어 BeanDefinition을 등록하고, BeanFactoryPostProcessor/BeanPostProcessor를 적용하고, singleton Bean을 생성한다.

Environment는 active profile과 property source를 제공한다. `application.yml`, 환경 변수, command line argument가 property source로 들어온다.

ApplicationEventPublisher는 context 안에서 이벤트를 발행한다. Bean은 `@EventListener`로 이벤트를 받을 수 있다. 단, transaction commit 전 이벤트 발행과 후 이벤트 발행은 의미가 다르다.

## 백엔드 실무 연결

일반 비즈니스 코드에서 ApplicationContext를 직접 주입받아 Bean을 찾는 것은 service locator 패턴이 되어 의존성이 숨겨질 수 있다. 필요한 Bean은 생성자 주입으로 명시하는 편이 좋다.

테스트에서 ApplicationContext를 띄우면 실제 Spring wiring을 검증할 수 있지만 느리다. 단순 도메인 테스트에는 context 없이 객체를 직접 생성한다.

이벤트 발행은 느슨한 결합에 도움이 되지만, 동기 listener가 오래 걸리면 발행 thread가 지연된다. 비동기 처리와 transaction boundary를 함께 설계한다.

## 예시

```java
@SpringBootApplication
class App {
    public static void main(String[] args) {
        ApplicationContext context = SpringApplication.run(App.class, args);
    }
}
```

Boot는 ApplicationContext를 만들고 설정/자동설정/컴포넌트를 로딩해 애플리케이션을 시작한다.

## 흔한 실수

- 비즈니스 코드에서 context로 Bean을 직접 찾는다.
  ```java
  PaymentGateway gateway = context.getBean(PaymentGateway.class);
  ```
- 모든 테스트에 `@SpringBootTest`를 사용한다.
  ```java
  @SpringBootTest
  class MoneyTest { }
  ```
- 이벤트 발행이 항상 transaction commit 이후라고 생각한다.
  ```java
  publisher.publishEvent(new OrderCreatedEvent(id));
  ```

## 체크 질문

1. ApplicationContext는 BeanFactory보다 어떤 기능을 더 제공하는가?
2. Environment는 profile과 property resolution에서 어떤 역할을 하는가?
3. ApplicationContext 직접 조회가 의존성을 숨기는 이유는 무엇인가?
4. Spring event와 transaction boundary를 함께 고려해야 하는 이유는 무엇인가?

## 요약

ApplicationContext는 Spring 애플리케이션의 중심 컨테이너로 BeanFactory 기능과 Environment, resource, event 기능을 제공한다. 일반 비즈니스 코드는 context 직접 조회보다 생성자 주입을 선호한다. 테스트와 이벤트 사용에서는 context 비용과 transaction 시점을 함께 고려해야 한다.

## 참고 출처

- [Spring Framework Reference - ApplicationContext](https://docs.spring.io/spring-framework/reference/core/beans/context-introduction.html): ApplicationContext 기능과 BeanFactory와의 관계를 반영했다.
- [Spring Framework Reference - Environment Abstraction](https://docs.spring.io/spring-framework/reference/core/beans/environment.html): Environment와 property/profile 기능을 반영했다.
- [Spring Framework Reference - Application Events](https://docs.spring.io/spring-framework/reference/core/beans/context-introduction.html#context-functionality-events): ApplicationEventPublisher와 event listener를 반영했다.

## 자체 검수

이 유닛은 ApplicationContext, BeanFactory, Environment, ResourceLoader, ApplicationEventPublisher, property source처럼 컨테이너 인터페이스 전용 개념으로 구성했다. 예시도 Boot context 생성과 context 직접 조회 문제라 Bean 정의 유닛과 구별된다.
