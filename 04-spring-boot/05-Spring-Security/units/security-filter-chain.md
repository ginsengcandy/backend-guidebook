# Security Filter Chain

## 학습 목표

Spring Security가 Servlet filter chain에 보안 필터들을 배치해 인증, 인가, CSRF, CORS, logout, exception handling을 처리하는 구조를 이해한다. `SecurityFilterChain`, `DelegatingFilterProxy`, `FilterChainProxy`, filter order, request matcher가 요청 처리에 어떤 영향을 주는지 설명할 수 있어야 한다.

## 핵심 개념

Security Filter Chain은 HTTP 요청에 적용되는 Spring Security 필터들의 순서 있는 목록이다. Spring Security 공식 문서는 Servlet container에 등록된 `DelegatingFilterProxy`가 Spring bean인 `FilterChainProxy`에 처리를 위임하고, `FilterChainProxy`가 요청에 맞는 `SecurityFilterChain`을 선택한다고 설명한다.

`SecurityFilterChain` bean은 `HttpSecurity` DSL로 구성한다. `authorizeHttpRequests`, `formLogin`, `httpBasic`, `csrf`, `cors`, `sessionManagement`, `oauth2ResourceServer` 같은 설정은 내부적으로 관련 필터를 추가하거나 설정한다. 필터 순서는 보안 동작의 의미를 결정하므로 임의로 앞뒤를 바꾸면 인증 전에 인가가 실행되거나 exception handling이 누락될 수 있다.

Request matcher는 어떤 요청에 어떤 chain이나 authorization rule을 적용할지 결정한다. 여러 `SecurityFilterChain` bean을 둘 수 있고, `securityMatcher("/api/**")`처럼 특정 경로에만 적용할 수 있다. 더 구체적인 chain이 먼저 평가되도록 order를 주의해야 한다.

Custom filter는 JWT 파싱, tenant 식별, 요청 로깅처럼 기본 필터 밖의 로직을 넣을 때 사용한다. `addFilterBefore`, `addFilterAfter`, `addFilterAt`로 위치를 정하지만, 이미 존재하는 인증 필터와 exception handling 흐름을 이해한 뒤 넣어야 한다.

## 동작 원리

Servlet container는 요청을 application filter chain에 전달한다. 여기에 등록된 `DelegatingFilterProxy`는 실제 작업을 Spring context 안의 `springSecurityFilterChain` bean에 위임한다. 이 bean이 `FilterChainProxy`이며, 내부에 여러 security filter chain을 가진다.

`FilterChainProxy`는 현재 request와 match되는 첫 `SecurityFilterChain`을 찾고, 그 chain의 보안 필터를 순서대로 실행한다. 예를 들어 CORS filter, CSRF filter, authentication filter, authorization filter, exception translation filter가 각자 request/response를 검사하거나 context를 바꾼다.

인가 단계에서 접근이 거부되면 `AccessDeniedException` 또는 authentication exception이 발생하고, exception handling filter가 401 또는 403 응답으로 변환한다. custom filter가 예외를 밖으로 던지는 위치에 따라 이 변환을 타지 못하고 500이 될 수 있으므로 위치와 예외 처리 방식이 중요하다.

## 백엔드 실무 연결

JWT 기반 API 서버에서는 `UsernamePasswordAuthenticationFilter`보다 앞에 custom JWT filter를 두어 Authorization header를 파싱하고 `SecurityContext`에 인증 객체를 저장한다. 이후 authorization filter는 이미 채워진 context를 보고 `/admin/**` 접근을 판단한다. 필터 위치가 뒤에 있으면 인가가 먼저 실행되어 항상 anonymous로 판단될 수 있다.

Spring Security 문서는 filter chain 구조를 명시적으로 설명하고, 여러 chain을 request matcher로 나눌 수 있음을 보여준다. 이 내용을 적용하면 `/api/**`는 stateless JWT, `/admin/**`은 form login session처럼 서로 다른 보안 정책을 하나의 애플리케이션에 분리할 수 있다.

OWASP는 보안 제어가 일관되게 적용되어야 한다고 강조한다. 실무에서는 특정 actuator, swagger, static resource를 permit할 때 matcher 범위가 너무 넓어 실제 API까지 열리지 않는지 테스트로 확인한다.

## 예시

```java
@Bean
SecurityFilterChain apiSecurity(HttpSecurity http, JwtAuthenticationFilter jwtFilter) throws Exception {
    return http
            .securityMatcher("/api/**")
            .csrf(csrf -> csrf.disable())
            .sessionManagement(session -> session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .addFilterBefore(jwtFilter, UsernamePasswordAuthenticationFilter.class)
            .authorizeHttpRequests(auth -> auth
                    .requestMatchers("/api/public/**").permitAll()
                    .anyRequest().authenticated())
            .build();
}
```

## 흔한 실수

1. permitAll matcher를 너무 넓게 둔다.

```java
.requestMatchers("/api/**").permitAll()
.anyRequest().authenticated()
```

뒤의 authenticated 규칙은 `/api/**`에 적용되지 않는다. 공개 API 범위를 `/api/public/**`처럼 좁힌다.

2. JWT 필터를 인가 필터 이후에 둔다.

```java
.addFilterAfter(jwtFilter, AuthorizationFilter.class)
```

인가 판단이 끝난 뒤 인증 객체를 넣어도 소용없다. 인증 필터는 authorization 전에 실행되도록 배치한다.

3. 여러 chain의 matcher 순서를 고려하지 않는다.

```java
@Order(1)
SecurityFilterChain all(HttpSecurity http) { return http.securityMatcher("/**")...; }
```

전체 matcher가 먼저 잡으면 더 구체적인 `/api/**` chain이 실행되지 않을 수 있다. 구체적인 chain에 더 높은 우선순위를 둔다.

4. custom filter에서 예외를 500으로 흘려보낸다.

```java
throw new RuntimeException("invalid token");
```

인증 실패는 authentication entry point를 통해 401로 변환해야 한다. custom filter 예외 처리와 `AuthenticationException` 사용을 맞춘다.

## 체크 질문

- `DelegatingFilterProxy`와 `FilterChainProxy`는 각각 어떤 역할을 하는가?
- 여러 `SecurityFilterChain`이 있을 때 어떤 chain이 선택되는가?
- custom JWT filter를 어디에 배치해야 authorization이 정상 동작하는가?
- request matcher를 넓게 잡으면 어떤 보안 사고가 생길 수 있는가?

## 요약

Security Filter Chain은 Spring Security가 HTTP 요청에 보안 기능을 적용하는 핵심 실행 경로다. 요청 matcher, 필터 순서, custom filter 위치를 정확히 설계해야 인증 객체 생성과 인가 판단이 의도한 순서로 동작한다.

## 참고 출처

- https://docs.spring.io/spring-security/reference/servlet/architecture.html : `DelegatingFilterProxy`, `FilterChainProxy`, `SecurityFilterChain` 구조와 filter order 개념을 반영했다.
- https://docs.spring.io/spring-security/reference/servlet/configuration/java.html : `SecurityFilterChain` bean과 `HttpSecurity` Java configuration 방식을 반영했다.
- https://owasp.org/www-project-top-ten/ : 접근 제어 오설정 위험과 보안 제어 일관성 관점을 실무 연결에 반영했다.

## 자체 검수

이 유닛은 `DelegatingFilterProxy`, `FilterChainProxy`, `SecurityFilterChain`, request matcher, custom filter order처럼 필터 체인 내부 구조에 특화했다. 예시와 실수도 matcher 범위, JWT filter 위치, multi-chain order 문제를 다루므로 인증 객체나 세션 유닛과 내용이 다르다.
