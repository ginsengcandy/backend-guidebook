# 쿠키와 세션

## 학습 목표

- Cookie, Set-Cookie, session id, server-side session store의 관계를 설명할 수 있다.
- HttpOnly, Secure, SameSite, Domain, Path, Max-Age 속성을 구분할 수 있다.
- 백엔드 인증에서 세션 고정, CSRF, cross-site cookie, load balancer sticky session 문제를 다룰 수 있다.

## 핵심 개념

쿠키는 서버가 `Set-Cookie` 응답 header로 브라우저에 저장시키고, 브라우저가 이후 조건에 맞는 요청에 `Cookie` header로 다시 보내는 작은 key-value 데이터다. HTTP 자체는 stateless하므로 쿠키는 인증 상태, 사용자 선호, 추적 식별자 같은 상태를 연결하는 데 쓰인다.

세션은 보통 서버가 상태를 저장하고 브라우저에는 session id만 쿠키로 주는 방식이다. session id는 서버의 session store에서 사용자 정보를 찾는 key다. Redis, RDB, in-memory store가 session store가 될 수 있다.

Cookie 속성은 보안과 범위를 결정한다. `HttpOnly`는 JavaScript에서 cookie 접근을 막아 XSS 이후 탈취 위험을 낮춘다. `Secure`는 HTTPS 요청에만 cookie를 보내게 한다. `SameSite`는 cross-site 요청에 cookie를 보낼지 제어해 CSRF 완화에 도움을 준다. `Domain`과 `Path`는 cookie가 전송될 host/path 범위를 정한다.

## 동작 원리

로그인 성공 시 서버는 session id를 만들고 session store에 사용자 상태를 저장한 뒤 `Set-Cookie: SESSION=...; HttpOnly; Secure; SameSite=Lax`를 응답한다. 브라우저는 같은 site의 후속 요청에 `Cookie: SESSION=...`을 보낸다. 서버는 session id로 store를 조회해 인증된 사용자를 복원한다.

세션 만료는 cookie 만료와 server-side session 만료가 모두 관여한다. 브라우저 cookie가 살아 있어도 server store에서 세션이 만료되면 인증은 실패한다. 반대로 server store에는 남아 있어도 브라우저가 cookie를 지우면 사용자는 새 세션으로 보인다.

분산 서버에서는 session store 공유가 필요하다. in-memory session만 쓰면 사용자가 A 서버에서 로그인한 뒤 B 서버로 라우팅될 때 세션을 찾지 못한다. sticky session으로 같은 서버에 붙이는 방법도 있지만, 서버 장애와 scale-in 상황에서 취약하다.

## 백엔드 실무 연결

인증 쿠키는 `HttpOnly`, `Secure`, 적절한 `SameSite`를 기본으로 검토한다. SPA와 API domain이 다르면 `SameSite=None; Secure`와 CORS credentials 설정이 함께 필요할 수 있다.

CSRF는 브라우저가 cross-site 요청에 cookie를 자동으로 붙이는 성질에서 나온다. SameSite가 완화책이지만 모든 시나리오를 대신하지 않는다. 상태 변경 요청에는 CSRF token, Origin/Referer 검증, SameSite 정책을 함께 고려한다.

세션 고정 공격을 막으려면 로그인 성공 시 session id를 재발급한다. 로그인 전 발급된 session id를 공격자가 알고 있으면, 로그인 후 같은 id가 유지될 때 위험해진다.

## 예시

```http
HTTP/1.1 200 OK
Set-Cookie: SESSION=s%3Aabc123; Path=/; HttpOnly; Secure; SameSite=Lax; Max-Age=1800
Content-Type: application/json

{"userId":42}
```

이 쿠키는 JavaScript에서 읽을 수 없고 HTTPS에서만 전송되며, 대부분의 cross-site subrequest에는 붙지 않는다.

## 흔한 실수

- 인증 쿠키에 `HttpOnly`를 빼서 XSS 피해를 키운다.
  ```http
  Set-Cookie: SESSION=abc123; Path=/; Secure
  ```
- `SameSite=None`에 `Secure`를 함께 두지 않는다.
  ```http
  Set-Cookie: SESSION=abc123; SameSite=None
  ```
- 분산 서버에서 in-memory session만 사용한다.
  ```yaml
  replicas: 3
  sessionStore: in-memory # 라우팅 서버가 바뀌면 로그인 풀림
  ```

## 체크 질문

1. 쿠키와 세션은 각각 어디에 상태를 저장하는가?
2. `HttpOnly`, `Secure`, `SameSite`는 각각 어떤 위험을 줄이는가?
3. 로그인 후 session id를 재발급해야 하는 이유는 무엇인가?
4. sticky session과 shared session store는 어떤 trade-off가 있는가?

## 요약

쿠키는 브라우저가 요청에 자동으로 붙이는 상태 저장 메커니즘이고, 세션은 서버가 상태를 저장한 뒤 cookie의 session id로 연결하는 방식이다. 백엔드 인증에서는 cookie attribute, session store, CSRF, session fixation, 분산 라우팅을 함께 설계해야 한다.

## 참고 출처

- [RFC 6265 - HTTP State Management Mechanism](https://www.rfc-editor.org/rfc/rfc6265): `Set-Cookie`, `Cookie`, Domain/Path 등 cookie 저장과 전송 모델을 반영했다.
- [MDN - Using HTTP cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies): HttpOnly, Secure, SameSite 등 보안 속성 설명을 반영했다.
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html): session id 보호, 재발급, 만료, 저장소 보안 관점을 반영했다.

## 자체 검수

이 유닛은 Set-Cookie, session id, HttpOnly, Secure, SameSite, Domain, Path, session fixation, CSRF처럼 쿠키/세션 전용 용어로 구성했다. 흔한 실수도 인증 쿠키 속성과 분산 세션 저장소 문제라 다른 네트워크 유닛에 그대로 붙일 수 없다.
