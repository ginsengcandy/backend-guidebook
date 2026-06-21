# SecurityContext

## 학습 목표

`SecurityContext`가 현재 실행 흐름의 `Authentication`을 보관하는 저장소라는 점을 이해한다. `SecurityContextHolder`, ThreadLocal strategy, `SecurityContextRepository`, session 저장, async/thread pool 전파 문제가 백엔드 요청 처리에서 어떻게 나타나는지 설명할 수 있어야 한다.

## 핵심 개념

`SecurityContext`는 현재 사용자 인증 정보를 담는 객체이며, 핵심 필드는 `Authentication`이다. Spring Security 공식 문서는 `SecurityContextHolder`가 context를 저장하고, 기본 전략으로 ThreadLocal을 사용한다고 설명한다. 그래서 같은 요청 처리 스레드에서는 어디서든 현재 인증 정보를 꺼낼 수 있다.

`SecurityContextHolder`는 static 접근 지점이다. `SecurityContextHolder.getContext().getAuthentication()`으로 현재 인증 객체를 얻을 수 있지만, 비즈니스 코드가 이 static API에 직접 강하게 의존하면 테스트가 어려워진다. Controller argument, method security, auditor aware 같은 프레임워크 통합 지점을 우선 고려한다.

`SecurityContextRepository`는 request 사이에 context를 저장하고 불러오는 책임을 가진다. 세션 기반 인증에서는 HTTP session에 context를 저장하고, stateless JWT에서는 매 요청 token을 검증해 context를 새로 만든 뒤 저장하지 않는 구성이 흔하다.

ThreadLocal은 async 처리에서 주의해야 한다. `@Async`, `CompletableFuture`, scheduler, 별도 executor로 넘어가면 기존 thread의 SecurityContext가 자동으로 전달되지 않을 수 있다. 필요하면 `DelegatingSecurityContextExecutor`, context snapshot 전달, 명시적 principal 인자 전달을 사용한다.

## 동작 원리

요청 초기에 security context 관련 필터가 repository에서 context를 읽어 `SecurityContextHolder`에 설정한다. 인증 필터가 성공하면 context의 authentication을 교체한다. 요청 처리가 끝나면 context를 저장하거나 비우고, ThreadLocal 누수를 막기 위해 holder를 clear한다.

세션 방식에서는 첫 로그인 성공 후 context가 session에 저장된다. 다음 요청에서는 session id로 session을 찾고, repository가 저장된 context를 복원한다. JWT stateless 방식에서는 session을 만들지 않고 bearer token을 매번 검증해 context를 구성한다.

async로 작업이 넘어가면 새 thread에는 기존 ThreadLocal 값이 없다. 만약 audit log나 도메인 이벤트 처리에서 현재 사용자 id가 필요하다면, async 작업 제출 시점에 principal id를 값으로 넘기거나 Spring Security의 delegating wrapper를 사용해야 한다.

## 백엔드 실무 연결

주문 생성 시 `createdBy`를 자동으로 채우려면 `AuditorAware`가 SecurityContext에서 user id를 읽도록 만들 수 있다. 다만 batch job이나 시스템 계정 작업에서는 인증 정보가 없을 수 있으므로 anonymous/system principal 정책을 별도로 둔다.

Spring Security 문서는 context holder strategy와 persistence filter/repository 흐름을 설명한다. 이를 실무에 적용하면 세션 API와 JWT API를 섞는 서비스에서 어떤 요청은 context를 session에 저장하고, 어떤 요청은 request마다 token에서 재구성할지 명확히 분리할 수 있다.

대규모 백엔드에서는 로그 MDC에 user id나 trace id를 넣을 때 SecurityContext를 참조하는 경우가 많다. 이때 요청 종료 후 context와 MDC를 모두 clear하지 않으면 thread pool 재사용 때문에 다음 요청 로그에 이전 사용자 정보가 섞일 수 있다.

## 예시

```java
public Optional<Long> currentUserId() {
    Authentication authentication = SecurityContextHolder.getContext().getAuthentication();
    if (authentication == null || !authentication.isAuthenticated()) {
        return Optional.empty();
    }
    LoginUser user = (LoginUser) authentication.getPrincipal();
    return Optional.of(user.id());
}
```

```java
@Bean
AuditorAware<Long> auditorAware() {
    return () -> {
        Authentication authentication = SecurityContextHolder.getContext().getAuthentication();
        if (authentication == null || !(authentication.getPrincipal() instanceof LoginUser user)) {
            return Optional.empty();
        }
        return Optional.of(user.id());
    };
}
```

## 흔한 실수

1. 비동기 작업에서 SecurityContext가 자동 전달된다고 믿는다.

```java
CompletableFuture.runAsync(() -> {
    Authentication auth = SecurityContextHolder.getContext().getAuthentication();
});
```

새 thread에는 context가 없을 수 있다. principal id를 명시적으로 넘기거나 delegating executor를 사용한다.

2. 요청 종료 후 context를 직접 만든 코드가 clear하지 않는다.

```java
SecurityContextHolder.getContext().setAuthentication(auth);
filterChain.doFilter(request, response);
```

custom filter에서 직접 설정했다면 `finally`에서 clear 흐름이 보장되는지 확인해야 한다. ThreadLocal 누수는 사용자 정보 섞임으로 이어질 수 있다.

3. anonymous authentication을 로그인 사용자로 착각한다.

```java
if (authentication != null) {
    Long userId = ((LoginUser) authentication.getPrincipal()).id();
}
```

anonymous principal은 문자열이나 별도 객체일 수 있다. authenticated 여부와 principal type을 함께 확인한다.

4. 비즈니스 로직 깊숙이 static holder 호출을 흩뿌린다.

테스트와 재사용이 어려워진다. 서비스 메서드 인자로 current user id를 전달하거나, 좁은 adapter에서만 context를 읽는다.

## 체크 질문

- `SecurityContextHolder`의 기본 저장 전략이 ThreadLocal이라는 것은 어떤 의미인가?
- 세션 기반 인증과 JWT 인증에서 SecurityContext 저장 방식은 어떻게 다른가?
- async 작업에서 현재 사용자 정보가 사라질 수 있는 이유는 무엇인가?
- anonymous authentication을 처리할 때 어떤 검사가 필요한가?

## 요약

SecurityContext는 현재 요청 또는 실행 흐름의 인증 객체를 담고, 기본적으로 ThreadLocal을 통해 접근된다. 세션 저장 여부, stateless 재구성, async 전파, 요청 종료 clear를 이해해야 사용자 정보 누수와 인증 정보 누락을 막을 수 있다.

## 참고 출처

- https://docs.spring.io/spring-security/reference/servlet/authentication/architecture.html : `SecurityContext`, `SecurityContextHolder`, ThreadLocal strategy 개념을 반영했다.
- https://docs.spring.io/spring-security/reference/servlet/authentication/persistence.html : `SecurityContextRepository`, context persistence, session 저장 방식을 반영했다.
- https://docs.spring.io/spring-security/reference/features/integrations/concurrency.html : async/concurrency 상황에서 SecurityContext 전파 도구를 반영했다.

## 자체 검수

이 유닛은 `SecurityContext`, `SecurityContextHolder`, ThreadLocal, `SecurityContextRepository`, context persistence, async 전파처럼 현재 인증 정보 저장소에 특화했다. 예시와 실수도 AuditorAware, CompletableFuture, anonymous principal, ThreadLocal clear 문제에 집중되어 Authentication 객체 설명과 분리된다.
