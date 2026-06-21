# Bean 생명주기

## 학습 목표

- Bean 생성, 의존성 주입, 초기화, 사용, 소멸 흐름을 설명할 수 있다.
- `@PostConstruct`, `@PreDestroy`, InitializingBean, DisposableBean, BeanPostProcessor를 이해한다.
- 백엔드에서 외부 연결 초기화와 자원 해제를 안전하게 처리할 수 있다.

## 핵심 개념

Bean 생명주기는 Spring 컨테이너가 Bean을 만들고 초기화하고 종료 시 정리하는 과정이다. singleton Bean은 보통 context 시작 시 생성되고 context 종료 시 destroy callback을 받는다.

초기화 callback은 의존성 주입이 끝난 뒤 실행된다. `@PostConstruct`, `InitializingBean.afterPropertiesSet`, custom init method가 있다. 소멸 callback은 context 종료 시 실행되며 `@PreDestroy`, `DisposableBean.destroy`, custom destroy method가 있다.

BeanPostProcessor는 Bean 초기화 전후에 개입할 수 있는 확장 지점이다. AOP proxy 생성, annotation 처리 등 Spring 내부 기능도 이 계층을 활용한다.

## 동작 원리

컨테이너는 Bean instance를 생성하고, 의존성을 주입하고, aware callback을 호출하고, BeanPostProcessor before initialization을 적용한 뒤 init callback을 실행한다. 그 후 after initialization processor가 적용되고 Bean이 사용 가능해진다.

Destroy callback은 singleton Bean에 대해 context 종료 시 실행된다. Prototype Bean은 생성 이후 컨테이너가 destroy lifecycle을 자동으로 끝까지 관리하지 않으므로 직접 정리가 필요할 수 있다.

초기화 단계에서 외부 API 호출이나 긴 작업을 넣으면 애플리케이션 시작 시간이 길어진다. readiness와 startup lifecycle을 구분하는 것이 좋다.

## 백엔드 실무 연결

Connection pool, scheduler, background worker는 시작/종료 lifecycle이 중요하다. 종료 시 worker를 멈추고 queue를 flush하지 않으면 graceful shutdown이 깨질 수 있다.

`@PostConstruct`에서 DB migration, 원격 설정 다운로드, 대량 cache warm-up을 수행하면 부팅 실패와 느린 배포를 만들 수 있다. 실패해도 되는 warm-up은 별도 lifecycle이나 lazy 처리로 분리한다.

`@PreDestroy`는 SIGTERM 후 context 종료 과정에서 호출될 수 있다. 하지만 강제 종료나 crash에서는 보장되지 않으므로 중요한 데이터 보존을 여기에만 의존하지 않는다.

## 예시

```java
@Component
class Worker {
    @PostConstruct
    void start() {
        // 가벼운 초기화만 수행
    }

    @PreDestroy
    void stop() {
        // thread pool 종료, buffer flush 등
    }
}
```

초기화/종료 callback은 자원 lifecycle에 쓰되, 긴 외부 작업을 넣지 않도록 주의한다.

## 흔한 실수

- `@PostConstruct`에 긴 외부 호출을 넣는다.
  ```java
  @PostConstruct void init() { remoteClient.fetchAll(); }
  ```
- `@PreDestroy`가 crash 상황에서도 항상 실행된다고 믿는다.
  ```java
  @PreDestroy void persistImportantState() { }
  ```
- prototype Bean destroy를 컨테이너가 자동 관리한다고 생각한다.
  ```java
  @Scope("prototype")
  class TempResource { }
  ```

## 체크 질문

1. Bean 초기화 callback은 의존성 주입 전후 중 언제 실행되는가?
2. BeanPostProcessor는 어떤 종류의 확장 지점인가?
3. `@PostConstruct`에 긴 작업을 넣으면 배포와 readiness에 어떤 문제가 생기는가?
4. Destroy callback에만 중요한 데이터 보존을 맡기면 위험한 이유는 무엇인가?

## 요약

Bean 생명주기는 생성, 주입, 초기화, 사용, 소멸의 흐름이다. 초기화/소멸 callback은 자원 준비와 해제에 유용하지만, 긴 외부 작업이나 중요한 영속 보장을 맡기면 위험하다. 백엔드에서는 graceful shutdown과 readiness를 lifecycle과 함께 설계해야 한다.

## 참고 출처

- [Spring Framework Reference - Bean Lifecycle](https://docs.spring.io/spring-framework/reference/core/beans/factory-nature.html): initialization/destroy callback과 BeanPostProcessor 흐름을 반영했다.
- [Spring Framework Reference - Bean Scopes](https://docs.spring.io/spring-framework/reference/core/beans/factory-scopes.html): singleton/prototype lifecycle 차이를 반영했다.
- [Jakarta Annotations - PostConstruct/PreDestroy](https://jakarta.ee/specifications/annotations/): lifecycle annotation의 의미를 반영했다.

## 자체 검수

이 유닛은 Bean lifecycle, PostConstruct, PreDestroy, BeanPostProcessor, init/destroy callback, graceful shutdown처럼 생명주기 전용 개념으로 구성했다. 예시도 worker 자원 초기화/종료라 Bean 등록 일반 유닛과 구별된다.
