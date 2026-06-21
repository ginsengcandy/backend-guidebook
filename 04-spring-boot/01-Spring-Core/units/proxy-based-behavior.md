# 프록시 기반 동작

## 학습 목표

- Spring의 여러 기능이 target 객체 앞에 proxy를 세워 method 호출을 가로채는 방식으로 동작함을 설명할 수 있다.
- JDK dynamic proxy, CGLIB proxy, self-invocation, final class/method 제약을 이해한다.
- 백엔드에서 `@Transactional`, `@Async`, `@Cacheable`이 적용되지 않는 문제를 진단할 수 있다.

## 핵심 개념

프록시는 실제 target 객체 대신 클라이언트가 호출하는 대리 객체다. Spring은 proxy를 통해 method 호출 전후에 transaction, security, cache, async 같은 부가 동작을 끼워 넣는다.

JDK dynamic proxy는 interface 기반 proxy다. 대상 Bean이 interface를 구현하면 interface 타입 proxy를 만들 수 있다. CGLIB proxy는 class를 subclassing해 proxy를 만든다. Final class나 final method는 subclass override가 어려워 CGLIB proxy 동작에 제약이 있다.

Self-invocation은 같은 객체 내부에서 자기 method를 호출하는 상황이다. `this.inner()`는 proxy를 거치지 않고 target method를 직접 호출하므로 `inner`에 붙은 `@Transactional` 같은 advice가 적용되지 않을 수 있다.

## 동작 원리

컨테이너는 Bean 생성 후 BeanPostProcessor 단계에서 proxy가 필요한 Bean을 감싸 proxy Bean으로 노출한다. 다른 Bean은 target이 아니라 proxy를 주입받는다.

외부 Bean이 proxy method를 호출하면 interceptor chain이 실행된다. Transaction interceptor는 transaction을 열고 target method를 호출한 뒤 commit/rollback한다. Cache interceptor는 cache hit면 target 호출을 건너뛸 수 있다.

하지만 target 내부에서 다른 method를 직접 호출하면 이 chain을 거치지 않는다. 그래서 annotation 위치와 호출 경로가 중요하다.

## 백엔드 실무 연결

`@Transactional`이 안 먹는 대표 사례는 private method, final method, self-invocation, Spring Bean이 아닌 객체에서 호출하는 경우다. Transaction boundary는 외부에서 호출되는 public service method에 두는 것이 일반적이다.

`@Async`도 proxy를 거쳐야 비동기로 실행된다. 같은 class 내부 호출이면 동기 실행될 수 있다. 비동기 method는 별도 Bean으로 분리하거나 호출 구조를 바꾼다.

`@Cacheable`은 cache key와 proxy 호출 경로가 중요하다. 내부 호출로 cache가 적용되지 않거나, mutable parameter를 key로 써서 cache miss가 반복될 수 있다.

## 예시

```java
@Service
class OrderService {
    public void outer() {
        inner(); // proxy를 거치지 않음
    }

    @Transactional
    public void inner() {
        // transaction이 기대대로 적용되지 않을 수 있음
    }
}
```

`inner()`를 외부 Bean에서 proxy를 통해 호출해야 transaction advice가 적용된다.

## 흔한 실수

- self-invocation에 `@Transactional`을 붙인다.
  ```java
  this.saveInTransaction();
  ```
- private method에 AOP annotation을 붙인다.
  ```java
  @Transactional
  private void save() { }
  ```
- final class/method에서 class proxy를 기대한다.
  ```java
  final class PaymentService { }
  ```

## 체크 질문

1. Spring proxy가 target method 호출 전후에 할 수 있는 일은 무엇인가?
2. JDK dynamic proxy와 CGLIB proxy는 생성 방식이 어떻게 다른가?
3. Self-invocation이 `@Transactional` 적용을 막을 수 있는 이유는 무엇인가?
4. `@Async`나 `@Cacheable`도 proxy 호출 경로가 중요한 이유는 무엇인가?

## 요약

Spring의 트랜잭션, 캐시, 비동기, 보안 기능 상당수는 프록시 기반으로 동작한다. 외부 Bean이 proxy를 호출해야 interceptor가 적용된다. Self-invocation, private/final method, Bean이 아닌 객체 호출은 annotation이 있어도 기대한 동작을 하지 않을 수 있다.

## 참고 출처

- [Spring Framework Reference - Proxying Mechanisms](https://docs.spring.io/spring-framework/reference/core/aop/proxying.html): JDK dynamic proxy, CGLIB proxy, self-invocation 제약을 반영했다.
- [Spring Framework Reference - Declarative Transaction Management](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html): `@Transactional` proxy mode와 method visibility 주의점을 반영했다.
- [Spring Framework Reference - Cache Abstraction](https://docs.spring.io/spring-framework/reference/integration/cache.html): cache annotation도 proxy 기반 interception과 연결됨을 반영했다.

## 자체 검수

이 유닛은 proxy, JDK dynamic proxy, CGLIB, self-invocation, interceptor chain, final method, `@Transactional` 미적용처럼 프록시 기반 동작 전용 개념으로 구성했다. 예시도 내부 호출로 transaction이 적용되지 않는 문제라 AOP 개념 유닛보다 Spring proxy 제약에 집중한다.
