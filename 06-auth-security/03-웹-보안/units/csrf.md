# CSRF

## 학습 목표

CSRF(Cross-Site Request Forgery)가 사용자의 인증 상태를 악용해 원치 않는 상태 변경 요청을 보내는 공격임을 이해한다. Cookie 자동 전송, SameSite, CSRF token, Origin/Referer 검증, stateless bearer token과의 차이를 설명할 수 있어야 한다.

## 핵심 개념

CSRF는 공격자 사이트가 피해자 브라우저로 대상 사이트에 요청을 보내게 만드는 공격이다. 세션 쿠키 기반 인증에서는 브라우저가 쿠키를 자동으로 붙이므로, 사용자가 로그인한 상태라면 공격 요청도 인증된 요청처럼 보일 수 있다.

CSRF token은 서버가 발급한 예측 불가능한 값을 상태 변경 요청에 요구하는 방식이다. 공격자 사이트는 같은 origin의 token을 읽을 수 없으므로 유효한 요청을 만들기 어렵다. 서버는 session 또는 cookie에 저장된 token과 request header/body token을 비교한다.

SameSite cookie는 cross-site 요청에서 cookie 전송을 제한한다. `Lax`는 대부분의 안전한 top-level navigation에는 허용하고, `Strict`는 더 엄격하며, `None`은 cross-site 전송을 허용하되 Secure가 필요하다. SameSite는 강력한 보조 방어지만 모든 브라우저/흐름을 대신하지는 않는다.

Bearer token을 Authorization header에 넣는 API는 브라우저가 자동으로 credential을 붙이지 않으므로 전통적 CSRF 위험이 낮다. 하지만 token을 cookie에 저장해 자동 전송되게 만들면 CSRF 위험이 다시 생긴다.

## 동작 원리

공격자는 `<form action="https://bank.example.com/transfer" method="POST">` 같은 페이지를 만들고 자동 submit을 유도한다. 피해자 브라우저는 bank.example.com 쿠키를 자동으로 붙인다. 서버가 CSRF token을 요구하지 않으면 요청이 성공할 수 있다.

CSRF 보호가 켜진 서버는 POST/PUT/PATCH/DELETE 같은 상태 변경 요청에서 token을 검사한다. token이 없거나 틀리면 403을 반환한다. GET 같은 safe method는 상태 변경을 하지 않아야 한다.

Origin/Referer 검증은 요청 출처가 허용된 origin인지 확인한다. 일부 환경에서 header가 없을 수 있어 정책을 신중히 정해야 하지만, 금융성 요청에는 유용한 추가 방어가 된다.

## 백엔드 실무 연결

관리자 세션 기반 콘솔에서 `POST /admin/users/{id}/lock`이 CSRF token 없이 동작하면 공격자가 관리자에게 링크를 클릭하게 해 계정을 잠글 수 있다. 관리자 기능은 SameSite cookie와 CSRF token, Origin 검증을 함께 적용한다.

OWASP CSRF Prevention Cheat Sheet는 synchronizer token, double submit cookie, SameSite, Origin 검증을 설명한다. Spring Security는 CSRF protection을 기본 제공하며, 세션 기반 브라우저 앱과 stateless API의 정책을 구분할 수 있다.

## 예시

```html
<input type="hidden" name="_csrf" value="9f4c...">
```

```java
http.csrf(csrf -> csrf
        .ignoringRequestMatchers("/api/token/**"));
```

## 흔한 실수

1. GET으로 상태를 변경한다.

```http
GET /account/delete
```

이미지 태그나 링크만으로 호출될 수 있다. 상태 변경은 non-safe method와 CSRF 보호를 사용한다.

2. 세션 기반 앱에서 CSRF를 무조건 끈다.

```java
http.csrf(csrf -> csrf.disable());
```

쿠키 자동 전송 구조가 그대로라면 위험하다. 인증 방식별로 결정한다.

3. SameSite만 믿고 token을 제거한다.

브라우저 호환성과 예외 흐름이 있다. 민감 작업은 token과 Origin 검증을 함께 고려한다.

4. CORS를 설정하면 CSRF가 해결된다고 생각한다.

CORS는 응답 읽기 제어이고 CSRF는 요청 전송 악용이다. 목적이 다르다.

## 체크 질문

- CSRF가 세션 쿠키 기반 인증에서 특히 위험한 이유는 무엇인가?
- CSRF token은 공격자가 유효한 요청을 만들기 어렵게 하는 원리가 무엇인가?
- Bearer token header 방식과 cookie 방식의 CSRF 위험은 어떻게 다른가?
- GET 요청으로 상태 변경을 하면 CSRF 관점에서 왜 위험한가?

## 요약

CSRF는 브라우저의 쿠키 자동 전송을 악용한 상태 변경 요청 위조다. 세션 기반 앱에서는 CSRF token, SameSite cookie, Origin/Referer 검증, safe method 준수를 적용해야 한다.

## 참고 출처

- https://owasp.org/www-community/attacks/csrf : CSRF 공격 개념과 브라우저 쿠키 자동 전송 위험을 반영했다.
- https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html : token, SameSite, Origin 검증 방어를 반영했다.
- https://docs.spring.io/spring-security/reference/servlet/exploits/csrf.html : Spring Security CSRF 보호와 적용 방식을 반영했다.

## 자체 검수

이 유닛은 CSRF token, SameSite, Origin/Referer 검증, cookie 자동 전송처럼 CSRF 전용 개념으로 작성했다. 예시와 실수도 GET 상태 변경, 세션 CSRF disable, CORS와 CSRF 혼동에 집중되어 XSS나 CORS 유닛과 다르다.
