# Method Security

## 학습 목표

Method Security가 URL 경계를 통과한 뒤 서비스 메서드 호출 단위로 권한을 검사하는 기능임을 이해한다. `@EnableMethodSecurity`, `@PreAuthorize`, `@PostAuthorize`, `@PreFilter`, `@PostFilter`, SpEL, proxy/self-invocation 제약이 백엔드 권한 설계에 어떤 영향을 주는지 설명할 수 있어야 한다.

## 핵심 개념

Method Security는 메서드 호출 전후에 authorization을 적용한다. Spring Security 공식 문서는 `@EnableMethodSecurity`로 활성화하고, `@PreAuthorize`와 `@PostAuthorize` 같은 annotation을 사용할 수 있다고 설명한다. URL rule보다 더 세밀하게 method argument, return object, authentication principal을 활용할 수 있다.

`@PreAuthorize`는 메서드 실행 전에 expression을 평가한다. `hasAuthority('ORDER_READ')`, `#userId == authentication.principal.id`, `@orderAuth.canRead(#orderId, authentication)`처럼 권한, 인자, bean method를 조합할 수 있다. 실행 전 차단되므로 불필요한 DB 변경을 막기 좋다.

`@PostAuthorize`는 메서드 실행 후 반환값을 보고 판단한다. `returnObject.ownerId == authentication.principal.id`처럼 조회 결과의 소유권을 검사할 수 있지만, 이미 DB 조회가 끝난 뒤이므로 대량 데이터나 민감 데이터에는 query 조건으로 먼저 제한하는 편이 더 안전하다.

Method Security도 Spring AOP proxy 기반 제약을 갖는다. 같은 class 내부 self-invocation은 annotation이 적용되지 않을 수 있고, final/private method에는 proxy 방식에 따라 적용이 어렵다. annotation 위치와 호출 경로를 테스트해야 한다.

## 동작 원리

`@EnableMethodSecurity`가 활성화되면 Spring은 method security interceptor/advisor를 등록한다. 보호 annotation이 붙은 bean method가 proxy를 통해 호출되면 interceptor가 현재 `Authentication`과 method invocation 정보를 가져와 authorization manager에게 판단을 요청한다.

SpEL expression은 method parameter 이름, authentication, principal, bean reference를 사용할 수 있다. parameter name을 쓰려면 컴파일 옵션이나 Spring의 parameter name discoverer가 이름을 알 수 있어야 한다. 이름 인식이 안 되면 `#p0`, `#a0` 같은 인덱스 접근을 사용할 수 있다.

검사가 실패하면 `AccessDeniedException`이 발생한다. 웹 요청 중이면 Spring Security exception handling이 403으로 변환할 수 있지만, async/event listener/batch context에서는 별도 예외 처리가 필요할 수 있다.

## 백엔드 실무 연결

주문 서비스에서 `/orders/{id}` URL은 authenticated만 요구하고, 실제 소유권은 `@PreAuthorize("@orderAuth.canRead(#orderId, authentication)")`로 서비스 메서드에서 검사할 수 있다. 이렇게 하면 REST controller, GraphQL resolver, batch command 등 여러 진입점이 같은 권한 규칙을 재사용한다.

Spring Security 문서는 method security가 authorization manager 기반으로 동작하며 annotation별 interceptor를 사용한다고 설명한다. 이 내용을 실무에 적용하면 URL rule은 거친 입구 제어, method security는 업무 기능 제어로 역할을 나눈다.

OWASP 접근 제어 지침은 서버 측에서 모든 권한 검사를 일관되게 수행해야 한다고 강조한다. Method Security는 controller마다 반복되는 권한 검사를 줄이는 장점이 있지만, query 자체에서 데이터 범위를 제한해야 하는 대량 목록 API에는 단독으로 충분하지 않을 수 있다.

## 예시

```java
@EnableMethodSecurity
@Configuration
class SecurityConfig {
}
```

```java
@Service
public class OrderService {
    @PreAuthorize("@orderAuthorization.canRead(#orderId, authentication)")
    public OrderDetail getOrder(Long orderId) {
        return orderRepository.findDetail(orderId)
                .map(OrderDetail::from)
                .orElseThrow();
    }

    @PreAuthorize("hasAuthority('ORDER_CANCEL')")
    public void cancel(Long orderId) {
        orderRepository.findById(orderId).orElseThrow().cancel();
    }
}
```

## 흔한 실수

1. Method Security 활성화를 빠뜨린다.

```java
@Configuration
class SecurityConfig {
}
```

`@PreAuthorize`가 붙어 있어도 동작하지 않는다. `@EnableMethodSecurity`를 추가하고 테스트로 403을 확인한다.

2. 같은 클래스 내부 호출에 권한 검사를 기대한다.

```java
public void outer(Long id) {
    inner(id);
}

@PreAuthorize("hasAuthority('ADMIN')")
public void inner(Long id) {
}
```

self-invocation은 proxy를 거치지 않을 수 있다. 외부 호출 경계에 annotation을 두거나 bean을 분리한다.

3. 목록 조회 후 `@PostFilter`로 대량 데이터를 거른다.

```java
@PostFilter("filterObject.ownerId == authentication.principal.id")
public List<Order> findAll() {
    return orderRepository.findAll();
}
```

DB에서 모든 주문을 읽은 뒤 메모리에서 거른다. query 조건에 owner id를 넣어 필요한 데이터만 조회한다.

4. SpEL에 복잡한 비즈니스 로직을 넣는다.

```java
@PreAuthorize("#cmd.amount < 10000 or hasRole('MANAGER') and ...")
```

표현식이 길어지면 테스트와 변경이 어렵다. 권한 bean method로 옮기고 단위 테스트를 작성한다.

## 체크 질문

- Method Security는 URL authorization과 어떤 점이 다른가?
- `@PreAuthorize`와 `@PostAuthorize`는 각각 언제 평가되는가?
- self-invocation이 method security를 우회할 수 있는 이유는 무엇인가?
- 대량 목록 API에서 `@PostFilter`보다 query 조건이 나은 이유는 무엇인가?

## 요약

Method Security는 서비스 메서드 단위로 principal, authority, method argument, return object를 사용해 권한을 검사한다. 강력하지만 proxy 호출 경로와 SpEL 복잡도, 대량 데이터 후처리 위험을 이해하고 URL rule과 query-level restriction을 함께 사용해야 한다.

## 참고 출처

- https://docs.spring.io/spring-security/reference/servlet/authorization/method-security.html : `@EnableMethodSecurity`, `@PreAuthorize`, interceptor 기반 method authorization을 반영했다.
- https://docs.spring.io/spring-framework/reference/core/aop/proxying.html : Spring AOP proxy와 self-invocation 제약을 흔한 실수에 반영했다.
- https://owasp.org/www-project-application-security-verification-standard/ : 서버 측 접근 제어 일관성, 권한 검사 요구를 실무 연결에 반영했다.

## 자체 검수

이 유닛은 `@EnableMethodSecurity`, `@PreAuthorize`, `@PostAuthorize`, SpEL, method security interceptor, self-invocation처럼 메서드 보안에 특화된 개념만 다룬다. 예시와 실수도 annotation 활성화, 내부 호출 우회, `@PostFilter` 대량 조회, 권한 bean 분리에 집중되어 URL 권한 처리 문서와 별도 내용을 갖는다.
