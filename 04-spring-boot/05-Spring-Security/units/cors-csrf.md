# CORS / CSRF

## 학습 목표

CORS와 CSRF가 모두 브라우저 보안과 관련되지만 서로 다른 문제를 다룬다는 점을 이해한다. Origin, preflight, Access-Control-Allow-Origin, credentials, CSRF token, SameSite cookie, stateless bearer token API의 차이를 설명할 수 있어야 한다.

## 핵심 개념

CORS(Cross-Origin Resource Sharing)는 브라우저가 다른 origin의 리소스에 접근할 수 있는지 서버 응답 헤더로 결정하는 메커니즘이다. MDN과 Fetch 표준은 origin이 scheme, host, port 조합이라고 설명한다. `https://app.example.com`에서 `https://api.example.com`을 호출하면 cross-origin 요청이다.

Preflight는 복잡한 cross-origin 요청 전에 브라우저가 보내는 OPTIONS 요청이다. 서버는 `Access-Control-Allow-Origin`, `Access-Control-Allow-Methods`, `Access-Control-Allow-Headers`, `Access-Control-Allow-Credentials`로 허용 범위를 응답한다. preflight가 실패하면 실제 요청은 브라우저에서 차단된다.

CSRF(Cross-Site Request Forgery)는 사용자의 인증 상태를 악용해 공격자 사이트가 원치 않는 상태 변경 요청을 보내는 공격이다. 세션 cookie 인증에서는 브라우저가 cookie를 자동으로 붙이기 때문에 위험하다. CSRF token은 공격자 사이트가 알 수 없는 값을 상태 변경 요청에 요구해 공격을 막는다.

CORS는 CSRF 방어가 아니다. CORS가 응답 읽기를 막아도 cross-site form POST 같은 요청 자체가 서버에 도달할 수 있다. 반대로 CSRF token이 있어도 허용 origin이 너무 넓으면 브라우저 클라이언트가 민감 응답을 읽을 수 있다. 두 설정은 목적이 다르다.

## 동작 원리

브라우저가 cross-origin fetch를 수행하면 요청 방식과 헤더에 따라 preflight가 먼저 나간다. 서버가 origin, method, header를 허용하면 브라우저가 실제 요청을 보낸다. credential 포함 요청에서는 `Access-Control-Allow-Credentials: true`와 구체적인 allow origin이 필요하며, wildcard `*`와 함께 사용할 수 없다.

CSRF 보호가 켜져 있으면 Spring Security는 상태 변경 요청에서 CSRF token을 검사한다. 서버 렌더링 form은 hidden input으로 token을 보내고, SPA는 cookie나 endpoint에서 token을 받아 header로 보낼 수 있다. token이 없거나 틀리면 403이 반환된다.

Authorization bearer token을 header에 넣는 stateless API는 브라우저가 자동으로 credential을 붙이는 구조가 아니므로 세션 cookie 기반 CSRF와 위험 모델이 다르다. 하지만 token을 cookie에 저장해 자동 전송되게 만들면 다시 CSRF 고려가 필요하다.

## 백엔드 실무 연결

SPA가 `https://app.example.com`에서 `https://api.example.com` API를 호출한다면 API 서버는 app origin만 명시적으로 허용해야 한다. 개발 편의를 위해 `allowedOrigins("*")`와 credentials true를 섞거나 모든 header/method를 열어두면 운영에서 민감 API가 넓게 노출된다.

Spring Security 문서는 CORS는 Spring MVC의 `CorsConfigurationSource`와 통합하고, CSRF는 기본적으로 브라우저 기반 상태 변경 요청을 보호한다고 설명한다. 실무에서는 JWT bearer API는 CSRF disable을 검토하되, 관리자 세션 페이지는 CSRF를 유지하는 식으로 security chain을 나눌 수 있다.

OWASP CSRF Cheat Sheet는 synchronizer token, SameSite cookie, custom request header를 방어 기법으로 제시한다. 이 내용을 적용하면 세션 로그인 기반 관리자 기능에는 CSRF token과 SameSite=Lax/Strict cookie를 함께 사용한다.

## 예시

```java
@Bean
CorsConfigurationSource corsConfigurationSource() {
    CorsConfiguration config = new CorsConfiguration();
    config.setAllowedOrigins(List.of("https://app.example.com"));
    config.setAllowedMethods(List.of("GET", "POST", "PATCH", "DELETE"));
    config.setAllowedHeaders(List.of("Authorization", "Content-Type", "X-CSRF-TOKEN"));
    config.setAllowCredentials(true);

    UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
    source.registerCorsConfiguration("/api/**", config);
    return source;
}
```

```java
http
    .cors(Customizer.withDefaults())
    .csrf(csrf -> csrf.ignoringRequestMatchers("/api/token/**"));
```

## 흔한 실수

1. credentials 요청에 wildcard origin을 쓴다.

```java
config.setAllowedOrigins(List.of("*"));
config.setAllowCredentials(true);
```

브라우저 정책과 맞지 않고 보안 의도도 불명확하다. credential이 필요하면 구체 origin을 허용한다.

2. CORS를 끄면 CSRF도 해결된다고 생각한다.

CORS는 브라우저의 cross-origin 응답 접근 제어이고, CSRF는 인증된 상태 변경 요청 위조다. 세션 cookie API는 CSRF token을 별도로 고려한다.

3. 운영 origin 목록에 localhost를 남긴다.

개발 도메인이 운영 API 응답을 읽을 수 있다. 환경별 CORS 설정을 분리하고 배포 검증에 포함한다.

4. bearer token을 cookie에 자동 전송되게 저장하고 CSRF를 끈다.

cookie가 자동 전송되면 CSRF 위험이 되살아난다. 저장 위치와 전송 방식에 맞춰 CSRF 정책을 결정한다.

## 체크 질문

- Origin은 어떤 세 요소로 구성되는가?
- Preflight 요청은 언제 발생하고 무엇을 확인하는가?
- CORS가 CSRF 방어가 아닌 이유는 무엇인가?
- Stateless bearer token API와 세션 cookie API의 CSRF 위험은 어떻게 다른가?

## 요약

CORS는 브라우저의 cross-origin 응답 접근을 제어하고, CSRF는 사용자의 인증 상태를 악용한 요청 위조를 막는다. origin 허용 범위, credentials 설정, CSRF token, SameSite cookie를 인증 방식별로 분리해 설계해야 한다.

## 참고 출처

- https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS : CORS, origin, preflight, allow headers 동작을 반영했다.
- https://docs.spring.io/spring-security/reference/servlet/exploits/cors.html : Spring Security CORS 통합과 필터 처리 순서를 반영했다.
- https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html : CSRF 공격 모델, token, SameSite 방어 기법을 반영했다.

## 자체 검수

이 유닛은 Origin, preflight, CORS response header, credentials, CSRF token, SameSite cookie처럼 CORS/CSRF에 특화된 브라우저 보안 개념으로 작성했다. 예시와 실수도 wildcard origin, CSRF 오해, localhost origin, cookie bearer token 문제에 집중되어 다른 Spring Security 유닛과 중복되지 않는다.
