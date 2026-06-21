# Bean

## 학습 목표

- Spring Bean이 IoC 컨테이너가 생성하고 관리하는 객체임을 설명할 수 있다.
- bean name, scope, singleton, prototype, dependency, BeanDefinition을 이해한다.
- 백엔드에서 어떤 객체를 Bean으로 등록해야 하는지 판단할 수 있다.

## 핵심 개념

Bean은 Spring IoC 컨테이너가 관리하는 객체다. 컨테이너는 BeanDefinition을 바탕으로 Bean class, scope, constructor argument, property, lifecycle callback을 알고 객체를 만든다.

기본 scope는 singleton이다. Spring singleton은 JVM 전체 싱글턴이 아니라 하나의 ApplicationContext 안에서 Bean instance가 하나라는 뜻이다. 요청마다 새 객체가 아니다.

Prototype scope는 요청할 때마다 새 Bean instance를 만든다. 하지만 prototype Bean의 전체 lifecycle을 컨테이너가 끝까지 관리하지 않으므로 자원 해제 책임을 주의해야 한다.

## 동작 원리

애플리케이션 시작 시 컨테이너는 대부분 singleton Bean을 미리 생성한다. 생성자 의존성을 확인하고, BeanPostProcessor를 적용하고, 초기화 callback을 호출한다.

Bean 이름은 기본적으로 class 이름을 lower camel case로 만든다. 같은 타입 Bean이 여러 개 있으면 이름, qualifier, primary 설정이 주입 결정에 영향을 준다.

Bean은 보통 service, repository, adapter, configuration component처럼 애플리케이션 조립과 cross-cutting 대상이 되는 객체에 적합하다. Entity, DTO, value object처럼 요청마다 생성되는 단순 데이터 객체는 Bean이 아니다.

## 백엔드 실무 연결

Singleton Bean은 여러 요청 스레드가 공유한다. 따라서 Bean field에는 요청별 상태를 저장하지 않는다. 의존성은 final로 두고, 요청 데이터는 method parameter나 지역 변수로 둔다.

외부 client, repository, service는 Bean으로 등록해 lifecycle과 설정을 관리한다. ObjectMapper, WebClient, DataSource 같은 expensive resource도 Bean으로 관리한다.

Prototype Bean을 singleton Bean에 직접 주입하면 시작 시 만들어진 하나의 instance가 계속 쓰일 수 있다. 필요할 때마다 새 instance가 필요하면 ObjectProvider를 검토한다.

## 예시

```java
@Service
class OrderService {
    private final OrderRepository orderRepository;

    OrderService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }
}
```

`OrderService`는 컨테이너가 관리하는 singleton Bean이다. repository 의존성도 컨테이너가 주입한다.

## 흔한 실수

- Singleton Bean에 요청별 상태를 둔다.
  ```java
  private Long currentUserId;
  ```
- DTO를 Bean으로 등록한다.
  ```java
  @Component
  record UserDto(Long id, String name) {}
  ```
- prototype Bean을 singleton처럼 주입받고 새로 생성된다고 착각한다.
  ```java
  Service(PrototypeWorker worker) { }
  ```

## 체크 질문

1. Spring singleton Bean은 어떤 범위에서 하나인가?
2. Bean으로 적합한 객체와 적합하지 않은 객체는 어떻게 구분하는가?
3. Singleton Bean에 mutable 요청 상태를 두면 왜 위험한가?
4. Prototype Bean을 singleton Bean에서 매번 새로 얻으려면 어떤 방식이 필요한가?

## 요약

Bean은 Spring 컨테이너가 생성하고 관리하는 객체다. 기본 singleton scope는 ApplicationContext 안에서 하나의 instance를 공유한다. 백엔드에서는 service/repository/client/configuration은 Bean으로 두고, DTO/entity/value object는 일반 객체로 다루는 것이 자연스럽다.

## 참고 출처

- [Spring Framework Reference - Bean Overview](https://docs.spring.io/spring-framework/reference/core/beans/definition.html): BeanDefinition과 Bean metadata를 반영했다.
- [Spring Framework Reference - Bean Scopes](https://docs.spring.io/spring-framework/reference/core/beans/factory-scopes.html): singleton/prototype scope 차이를 반영했다.
- [Spring Framework Reference - Dependencies](https://docs.spring.io/spring-framework/reference/core/beans/dependencies.html): Bean 의존 관계와 주입 방식을 반영했다.

## 자체 검수

이 유닛은 Bean, BeanDefinition, scope, singleton, prototype, bean name, ObjectProvider처럼 Spring Bean 전용 개념으로 구성했다. 예시도 singleton service Bean과 요청 상태 공유 문제라 IoC/DI 일반 설명과 구별된다.
