# Authorization

## 학습 목표

HTTP `Authorization` header가 클라이언트의 인증 정보를 서버에 전달하는 표준 위치라는 점을 이해한다. Bearer token, Basic authentication, scheme, challenge, 401 `WWW-Authenticate`, token leakage 위험을 설명할 수 있어야 한다.

## 핵심 개념

`Authorization` header는 인증 자격 증명을 담는다. 형식은 `Authorization: <scheme> <credentials>`이며, 대표 scheme으로 `Bearer`, `Basic`이 있다. Bearer token은 소지자가 곧 권한을 갖는 token이므로 유출 방지가 핵심이다.

Basic authentication은 `username:password`를 base64로 인코딩해 보낸다. 암호화가 아니므로 HTTPS 없이 사용하면 위험하다. API 내부 도구나 단순 서버 간 인증에 쓰일 수 있지만, 사용자 로그인 API의 장기 인증 방식으로는 제한적이다.

Bearer authentication은 OAuth 2.0 access token이나 JWT를 보낼 때 흔하다. RFC 6750은 bearer token을 Authorization header, form body, URI query로 전달하는 방식을 정의하지만, query parameter는 로그와 referer에 남기 쉬워 피하는 것이 좋다.

`WWW-Authenticate` header는 서버가 클라이언트에게 필요한 인증 방식을 알려주는 challenge다. 인증이 없거나 실패한 요청에는 401과 함께 적절한 challenge를 줄 수 있다. 권한 부족인 403과는 구분된다.

## 동작 원리

클라이언트는 보호 API 호출 시 Authorization header를 보낸다. 서버의 인증 필터는 scheme을 확인하고 credential을 추출한다. Bearer token이면 signature/expiration/scope를 검증하고, Basic이면 user lookup과 password 검증을 수행한다.

인증이 실패하면 서버는 SecurityContext를 비우고 401 응답을 반환한다. OAuth2 resource server는 `WWW-Authenticate: Bearer error="invalid_token"` 같은 정보를 줄 수 있다. 인증은 됐지만 scope가 부족하면 403이 된다.

Authorization header는 프록시와 로그에서 특별히 보호해야 한다. access log, APM span attribute, error dump에 token 원문이 남으면 탈취와 같은 효과가 있다. gateway와 애플리케이션 로그에서 마스킹한다.

## 백엔드 실무 연결

JWT API에서는 모든 보호 endpoint가 `Authorization: Bearer`를 요구한다. refresh endpoint는 refresh token을 body나 httpOnly cookie로 받을 수 있지만, access token은 header로 보내는 구조가 일반적이다. WebSocket이나 SSE처럼 header 제약이 있는 경우 별도 handshake 보안 설계가 필요하다.

RFC 9110은 Authorization과 WWW-Authenticate framework를 정의하고, RFC 6750은 bearer token 사용 규칙을 제공한다. OWASP는 credential과 token이 URL, 로그, 브라우저 기록에 남지 않게 하라고 강조한다.

실무에서는 API gateway에서 Authorization header를 upstream으로 넘길지, 검증 후 사용자 정보를 별도 header로 넘길지 결정한다. 후자의 경우 내부 header spoofing을 막기 위해 외부 요청의 동일 header를 제거해야 한다.

## 예시

```http
GET /api/orders
Authorization: Bearer eyJhbGciOiJSUzI1NiIs...
```

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer error="invalid_token", error_description="The access token expired"
```

## 흔한 실수

1. Access token을 query parameter로 보낸다.

```http
GET /orders?access_token=eyJ...
```

URL 로그, 브라우저 기록, referer에 남을 수 있다. Authorization header를 사용한다.

2. Authorization header를 원문 로그로 남긴다.

```java
log.info("headers={}", request.getHeader("Authorization"));
```

token 유출과 같다. scheme만 남기거나 마스킹한다.

3. 403 상황에 401 challenge를 반환한다.

인증된 사용자의 권한 부족과 미인증을 혼동한다. 클라이언트가 불필요하게 재로그인을 시도할 수 있다.

4. 내부 사용자 정보 header를 외부에서 받아들인다.

```http
X-User-Id: 1
```

gateway가 보장하지 않는다면 쉽게 위조된다. 외부 입력 header를 제거하고 신뢰 경계를 둔다.

## 체크 질문

- Authorization header의 기본 형식은 무엇인가?
- Bearer token을 URL query로 보내면 어떤 유출 경로가 생기는가?
- 401의 `WWW-Authenticate`와 403은 어떻게 다른가?
- API gateway가 사용자 정보 header를 추가할 때 spoofing을 막는 방법은 무엇인가?

## 요약

Authorization header는 HTTP 인증 정보를 전달하는 표준 위치이며, Bearer token과 Basic scheme이 대표적이다. token은 소지자 권한이므로 header 마스킹, HTTPS, 401/403 구분, gateway 신뢰 경계가 중요하다.

## 참고 출처

- https://www.rfc-editor.org/rfc/rfc9110 : HTTP authentication framework, Authorization, WWW-Authenticate 의미를 반영했다.
- https://www.rfc-editor.org/rfc/rfc6750 : OAuth2 Bearer token 전달 방식과 보안 고려사항을 반영했다.
- https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html : credential/token 보호, 로그 노출 방지 관점을 반영했다.

## 자체 검수

이 유닛은 Authorization header, Bearer, Basic, WWW-Authenticate, 401 challenge, token leakage처럼 인증 header에 특화했다. 예시와 실수도 query token, header 로그, gateway spoofing 문제에 집중되어 Spring Security 인증 유닛과도 HTTP header 관점으로 구별된다.
