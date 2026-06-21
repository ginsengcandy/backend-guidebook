# AOP

## 학습 목표

- AOP가 횡단 관심사를 핵심 비즈니스 로직과 분리하는 방식임을 설명할 수 있다.
- aspect, advice, pointcut, join point, weaving 용어를 이해한다.
- 백엔드에서 transaction, logging, security, metrics가 AOP와 어떻게 연결되는지 설명할 수 있다.

## 핵심 개념

AOP(Aspect-Oriented Programming)는 여러 모듈에 반복되는 횡단 관심사를 분리하는 프로그래밍 방식이다. 로깅, 트랜잭션, 보안, 메트릭, 캐싱이 대표적이다.

Aspect는 횡단 관심사를 담은 모듈이다. Advice는 언제 무엇을 실행할지 나타내며, before, after, around advice가 있다. Pointcut은 어떤 join point에 advice를 적용할지 고르는 조건이다.

Spring AOP는 주로 method execution join point에 적용된다. AspectJ처럼 모든 join point를 지원하는 방식과 달리, Spring은 프록시 기반 AOP를 사용한다.

## 동작 원리

Spring은 대상 Bean 앞에 proxy를 만들고, 클라이언트가 proxy method를 호출하면 advice가 먼저 실행된다. 그 뒤 실제 target method가 호출된다. `@Transactional`도 transaction advice가 method 호출 앞뒤에 개입하는 방식이다.

Around advice는 method 실행 전후를 감싸며, 실제 method 호출 여부와 예외 처리를 제어할 수 있다. 잘못 작성하면 target method가 실행되지 않거나 예외가 삼켜질 수 있다.

Pointcut이 너무 넓으면 의도하지 않은 Bean까지 AOP 대상이 된다. 너무 좁으면 필요한 method에 적용되지 않는다. annotation 기반 pointcut은 의도를 드러내기 쉽다.

## 백엔드 실무 연결

트랜잭션은 AOP의 가장 흔한 실무 사례다. Service method에 `@Transactional`을 붙이면 proxy가 transaction 시작/commit/rollback을 처리한다. 따라서 proxy를 거치지 않는 내부 호출은 advice가 적용되지 않을 수 있다.

API logging과 metrics도 AOP로 구현할 수 있지만, request/response body 전체를 aspect에서 무조건 로깅하면 개인정보 노출과 성능 문제가 생긴다.

Security method authorization도 AOP와 비슷한 방식으로 method 호출을 가로챈다. 비즈니스 규칙과 authorization rule을 섞지 않도록 경계를 정한다.

## 예시

```java
@Aspect
@Component
class TimingAspect {
    @Around("@annotation(Measured)")
    Object measure(ProceedingJoinPoint pjp) throws Throwable {
        long start = System.nanoTime();
        try {
            return pjp.proceed();
        } finally {
            long elapsed = System.nanoTime() - start;
            // metric 기록
        }
    }
}
```

`@Measured`가 붙은 method 실행 시간을 측정한다. 비즈니스 method 안에 측정 코드를 반복하지 않아도 된다.

## 흔한 실수

- 내부 호출에도 AOP가 적용된다고 생각한다.
  ```java
  public void outer() { inner(); }
  @Transactional public void inner() { }
  ```
- around advice에서 `proceed()`를 호출하지 않는다.
  ```java
  @Around("...")
  Object around(ProceedingJoinPoint pjp) { return null; }
  ```
- pointcut을 너무 넓게 잡는다.
  ```java
  @Around("execution(* com.example..*(..))")
  ```

## 체크 질문

1. AOP가 횡단 관심사를 분리한다는 말은 무엇인가?
2. Aspect, advice, pointcut은 각각 무엇을 의미하는가?
3. Spring AOP가 proxy 기반이라는 점은 내부 호출에 어떤 영향을 주는가?
4. Logging aspect에서 개인정보와 성능을 조심해야 하는 이유는 무엇인가?

## 요약

AOP는 트랜잭션, 로깅, 보안, 메트릭 같은 횡단 관심사를 핵심 로직에서 분리한다. Spring AOP는 프록시 기반 method execution 중심으로 동작한다. 백엔드에서는 `@Transactional` 내부 호출, pointcut 범위, around advice의 `proceed()` 호출을 특히 주의해야 한다.

## 참고 출처

- [Spring Framework Reference - Aspect Oriented Programming](https://docs.spring.io/spring-framework/reference/core/aop.html): Spring AOP 개념과 proxy 기반 동작을 반영했다.
- [Spring Framework Reference - AOP Pointcuts](https://docs.spring.io/spring-framework/reference/core/aop/ataspectj/pointcuts.html): pointcut expression과 advice 적용 조건을 반영했다.
- [Spring Framework Reference - Declarative Transaction Management](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative.html): `@Transactional`이 AOP 기반으로 동작하는 실무 사례를 반영했다.

## 자체 검수

이 유닛은 AOP, aspect, advice, pointcut, join point, around advice, `@Transactional` advice처럼 AOP 전용 개념으로 구성했다. 예시도 annotation 기반 timing aspect라 프록시 세부 유닛과 구별된다.
