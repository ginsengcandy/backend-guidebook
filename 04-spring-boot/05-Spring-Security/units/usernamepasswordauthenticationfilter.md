# UsernamePasswordAuthenticationFilter

## 학습 목표

`UsernamePasswordAuthenticationFilter`가 폼 로그인 요청에서 username과 password를 추출해 인증을 시도하는 필터임을 이해한다. Login URL, `AuthenticationManager`, `AuthenticationSuccessHandler`, `AuthenticationFailureHandler`, session 생성, JSON 로그인 커스터마이징이 어떻게 연결되는지 설명할 수 있어야 한다.

## 핵심 개념

`UsernamePasswordAuthenticationFilter`는 기본적으로 `/login` POST 요청에서 `username`과 `password` 파라미터를 읽어 `UsernamePasswordAuthenticationToken`을 만든다. Spring Security 공식 문서는 이 필터가 form login authentication의 핵심 필터이며, 인증 성공 시 `SecurityContext` 저장과 성공 처리를 이어간다고 설명한다.

`AuthenticationManager`는 필터가 만든 미인증 token을 검증하는 진입점이다. 보통 `DaoAuthenticationProvider`가 `UserDetailsService`로 사용자를 조회하고, `PasswordEncoder`로 비밀번호를 검증한다. 검증 성공 후에는 principal과 authorities를 가진 authenticated token이 반환된다.

Success handler와 failure handler는 인증 결과 응답을 만든다. 전통적인 서버 렌더링 앱은 성공 시 redirect하고, REST API는 JSON 응답이나 token 발급 응답을 반환한다. failure handler는 잘못된 비밀번호, 잠긴 계정, 존재하지 않는 사용자 같은 실패를 401로 정리한다.

JSON 로그인 API에서는 기본 form parameter 방식이 맞지 않을 수 있다. 이 경우 필터를 상속하거나 `AuthenticationConverter`를 사용해 request body에서 email/password를 읽고, 성공 handler에서 access token 또는 사용자 요약을 반환하도록 구성한다.

## 동작 원리

요청이 filter chain을 지나 `/login` POST와 매칭되면 필터의 `attemptAuthentication`이 실행된다. 필터는 request에서 username/password를 추출하고, `UsernamePasswordAuthenticationToken.unauthenticated` 형태의 인증 요청 객체를 만든 뒤 `AuthenticationManager`에 넘긴다.

Provider가 인증에 성공하면 `successfulAuthentication`이 호출된다. 여기서 `SecurityContextHolder`에 인증 결과가 저장되고, remember-me, session authentication strategy, success handler가 이어진다. 실패하면 `unsuccessfulAuthentication`이 호출되어 context를 비우고 failure handler가 응답한다.

세션 기반 로그인에서는 성공한 `Authentication`이 HTTP session에 저장되어 다음 요청에서 복원된다. stateless JWT API라면 이 필터를 직접 쓰기보다 로그인 endpoint에서 credential 검증 후 token을 발급하고, 이후 요청은 bearer token 필터가 담당하는 구조를 택할 수 있다.

## 백엔드 실무 연결

관리자 콘솔처럼 브라우저 기반 세션 로그인을 쓰는 서비스에서는 기본 form login이 충분히 유용하다. 로그인 실패 횟수 제한, 계정 잠금, audit log, success handler redirect, CSRF 보호를 함께 구성한다. 반면 모바일 API는 JSON body 로그인과 token 응답이 필요해 기본 필터를 그대로 쓰기 어렵다.

Spring Security 문서는 form login 흐름에서 username/password 필터와 success/failure handling을 상세히 설명한다. 이를 적용하면 “로그인 URL을 controller로 직접 구현할지, 필터로 처리할지”를 선택할 때 session 저장과 SecurityContext 설정을 누가 담당하는지 명확히 할 수 있다.

OWASP Authentication Cheat Sheet는 로그인 실패 메시지, rate limiting, credential 보호를 강조한다. 이 기준을 반영하면 failure handler는 “아이디 없음”과 “비밀번호 틀림”을 과도하게 구분하지 않고, IP/계정 단위 실패 횟수를 기록한다.

## 예시

```java
@Bean
SecurityFilterChain adminSecurity(HttpSecurity http) throws Exception {
    return http
            .securityMatcher("/admin/**", "/login")
            .formLogin(form -> form
                    .loginPage("/login")
                    .loginProcessingUrl("/login")
                    .successHandler((request, response, authentication) -> {
                        response.sendRedirect("/admin");
                    })
                    .failureHandler((request, response, exception) -> {
                        response.sendError(HttpServletResponse.SC_UNAUTHORIZED);
                    }))
            .authorizeHttpRequests(auth -> auth
                    .requestMatchers("/login").permitAll()
                    .anyRequest().hasRole("ADMIN"))
            .build();
}
```

## 흔한 실수

1. JSON body를 보내면서 기본 form login 필터가 읽을 것이라 기대한다.

```json
{"email":"a@example.com","password":"secret"}
```

기본 필터는 request parameter의 `username`, `password`를 읽는다. JSON 로그인은 converter 또는 별도 endpoint/필터를 구현한다.

2. PasswordEncoder 없이 평문 비교를 한다.

```java
if (rawPassword.equals(user.getPassword())) {
    return authenticated;
}
```

비밀번호는 bcrypt, argon2 같은 해시로 저장하고 `PasswordEncoder.matches`로 검증한다.

3. 로그인 실패 사유를 과도하게 노출한다.

```json
{"error":"존재하지 않는 이메일입니다"}
```

사용자 enumeration에 악용될 수 있다. 외부 응답은 일반화하고 내부 로그에만 상세 사유를 남긴다.

4. 로그인 URL에 CSRF 정책을 고려하지 않는다.

브라우저 세션 기반 form login은 CSRF 보호가 중요하다. API token 로그인과 브라우저 form login의 CSRF 요구사항을 구분한다.

## 체크 질문

- `UsernamePasswordAuthenticationFilter`는 기본적으로 어떤 요청과 파라미터를 처리하는가?
- 인증 성공 후 success handler 전에 어떤 보안 상태가 저장되는가?
- JSON 로그인 API에서 기본 form login을 그대로 쓰기 어려운 이유는 무엇인가?
- 로그인 실패 메시지를 일반화해야 하는 보안 이유는 무엇인가?

## 요약

`UsernamePasswordAuthenticationFilter`는 form login의 username/password를 인증 요청으로 바꾸고, 인증 성공/실패 후 SecurityContext와 응답 처리를 연결하는 필터다. 세션 기반 웹 로그인에는 적합하지만, JSON/JWT 로그인은 credential 추출과 응답 방식을 별도로 설계해야 한다.

## 참고 출처

- https://docs.spring.io/spring-security/reference/servlet/authentication/passwords/form.html : form login과 `UsernamePasswordAuthenticationFilter` 흐름을 반영했다.
- https://docs.spring.io/spring-security/reference/servlet/authentication/passwords/index.html : password authentication, `UserDetailsService`, `PasswordEncoder` 연결을 반영했다.
- https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html : 로그인 실패 응답, credential 보호, rate limiting 관점을 실무 연결에 반영했다.

## 자체 검수

이 유닛은 `UsernamePasswordAuthenticationFilter`, form login, `UsernamePasswordAuthenticationToken`, success/failure handler, JSON 로그인 커스터마이징을 중심으로 작성했다. 예시와 실수도 로그인 파라미터, PasswordEncoder, 실패 메시지, CSRF form login 문제에 한정되어 일반 필터 체인 문서와 겹치지 않는다.
