# JWT 인증

## 학습 목표

JWT 인증이 서명된 토큰의 claim을 검증해 사용자를 식별하는 방식임을 이해한다. Header, payload, signature, claim, JWS, issuer, audience, key rotation, token storage 위험을 설명할 수 있어야 한다.

## 핵심 개념

JWT는 header, payload, signature로 구성된다. Header는 알고리즘과 key id, payload는 claim set, signature는 변조 검증을 담당한다. JWT payload는 암호화가 아니라 base64url 인코딩이므로 누구나 읽을 수 있다.

Claim은 토큰에 담긴 주장이다. `sub`, `iss`, `aud`, `exp`, `iat`, `nbf`, `jti` 같은 registered claim과 서비스별 custom claim이 있다. 인증에는 subject와 만료, 발급자, 대상 API 검증이 특히 중요하다.

서명 알고리즘은 신뢰 모델을 결정한다. HS256은 공유 secret을 사용하고, RS256/ES256은 private key로 서명하고 public key로 검증한다. 여러 리소스 서버가 검증하는 구조에서는 공개키와 JWK Set을 사용하는 편이 키 배포에 유리하다.

JWT 인증은 stateless하게 보이지만 완전히 상태가 없는 것은 아니다. 로그아웃, 강제 차단, 권한 즉시 회수, refresh token 관리는 서버 상태가 필요하다. 짧은 access token과 별도 refresh token 전략이 일반적이다.

## 동작 원리

클라이언트는 `Authorization: Bearer <jwt>`로 토큰을 보낸다. 서버는 토큰 구조를 파싱하고, header의 algorithm과 key id에 맞는 key로 signature를 검증한다. 이후 `exp`, `nbf`, `iss`, `aud`를 검사하고 subject를 principal로 만든다.

검증이 끝나면 claim을 authority나 scope로 매핑한다. 예를 들어 `scope: "orders:read admin"`은 `SCOPE_orders:read`, `SCOPE_admin`으로 변환될 수 있다. 권한 claim이 오래된 경우 토큰 만료 전까지 변경이 반영되지 않는다.

Key rotation이 있으면 새 key로 서명하고 이전 public key도 일정 기간 검증에 유지한다. `kid`를 이용해 어떤 key로 검증할지 선택한다. rotation 절차가 없으면 key 유출 대응이 어렵다.

## 백엔드 실무 연결

마이크로서비스 환경에서 인증 서버가 JWT를 발급하고 여러 API 서버가 public key로 검증하면 중앙 세션 조회 없이 인증을 처리할 수 있다. 하지만 계정 정지나 관리자 권한 회수를 즉시 반영해야 한다면 access token TTL을 짧게 두거나 introspection/denylist를 추가한다.

RFC 7519는 JWT claim과 구조를 정의하고, OWASP JWT Cheat Sheet는 알고리즘 혼동, 민감정보 claim, token storage 위험을 설명한다. Spring Security Resource Server 문서는 issuer와 JWK를 통한 검증 설정을 제공한다. 이 내용을 반영해 자체 파서보다 검증된 라이브러리를 사용한다.

## 예시

```http
Authorization: Bearer eyJhbGciOiJSUzI1NiIsImtpZCI6IjIwMjYtMDYifQ...
```

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://auth.example.com
```

## 흔한 실수

1. JWT payload에 민감정보를 넣는다.

```json
{"sub":"1","password":"secret","cardNo":"4111111111111111"}
```

payload는 쉽게 디코딩된다. 민감정보는 claim에 넣지 않는다.

2. issuer와 audience를 검증하지 않는다.

다른 서비스용 토큰이 통과할 수 있다. `iss`와 `aud`를 API별로 확인한다.

3. 긴 만료의 access token만 사용한다.

탈취 시 피해 시간이 길고 권한 회수가 어렵다. 짧은 TTL과 refresh token을 사용한다.

4. 서명 알고리즘을 토큰 header만 믿고 처리한다.

알고리즘 혼동 공격 위험이 있다. 서버가 허용 알고리즘과 key를 고정한다.

## 체크 질문

- JWT payload가 암호화된 것이 아닌 이유는 무엇인가?
- `iss`와 `aud` 검증은 어떤 공격을 줄이는가?
- 공개키 기반 JWT 검증이 여러 리소스 서버에 유리한 이유는 무엇인가?
- JWT 로그아웃과 권한 즉시 회수가 어려운 이유는 무엇인가?

## 요약

JWT 인증은 서명된 claim을 검증해 요청마다 사용자와 권한을 재구성하는 방식이다. 안전한 사용에는 민감정보 claim 금지, issuer/audience/expiration 검증, key rotation, 짧은 access token, refresh token 전략이 필요하다.

## 참고 출처

- https://www.rfc-editor.org/rfc/rfc7519 : JWT 구조와 registered claims를 반영했다.
- https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_for_Java_Cheat_Sheet.html : JWT 보안 위험과 방어 기준을 반영했다.
- https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/jwt.html : Spring Security JWT resource server 검증 방식을 반영했다.

## 자체 검수

이 유닛은 JWT header/payload/signature, claim, issuer, audience, JWK, key rotation처럼 JWT 인증에 특화했다. 예시와 실수도 민감정보 claim, 알고리즘 검증, 권한 회수 문제를 다뤄 세션 인증 문서와 분명히 다르다.
