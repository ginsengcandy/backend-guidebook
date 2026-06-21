# JWT 기반 인증

## 학습 목표

JWT 기반 인증이 서명된 token을 클라이언트가 보관하고 매 요청 `Authorization: Bearer` 헤더로 제시하는 방식임을 이해한다. Header, payload, signature, claim, issuer, audience, expiration, JWK, stateless resource server가 백엔드 API 보안에 어떤 의미를 갖는지 설명할 수 있어야 한다.

## 핵심 개념

JWT(JSON Web Token)는 header, payload, signature 세 부분으로 구성된 compact token 형식이다. RFC 7519는 JWT가 claims set을 JSON 객체로 표현하고, JWS 서명 또는 JWE 암호화와 함께 사용할 수 있다고 설명한다. 일반적인 API 인증에서는 서명된 JWS 형태가 많이 쓰인다.

Claim은 token 안의 주장이다. `sub`는 subject, `iss`는 issuer, `aud`는 audience, `exp`는 expiration time, `iat`는 issued at을 뜻한다. 커스텀 claim으로 role이나 scope를 넣을 수 있지만, token 크기와 권한 최신성 문제를 고려해야 한다.

Signature는 token 변조를 탐지한다. HMAC은 같은 secret으로 서명과 검증을 하고, RSA/ECDSA는 private key로 서명하고 public key로 검증한다. 여러 서비스가 token을 검증해야 하는 환경에서는 공개키 기반 JWK Set URI를 쓰는 구성이 흔하다.

Stateless 인증은 서버가 access token 상태를 세션처럼 저장하지 않는다는 뜻이다. 장점은 수평 확장이 쉽다는 점이고, 단점은 발급된 token을 만료 전 즉시 폐기하기 어렵다는 점이다. 그래서 짧은 access token 만료와 refresh token 회전 전략이 함께 쓰인다.

## 동작 원리

클라이언트가 `Authorization: Bearer <token>`을 보내면 bearer token filter가 token을 추출한다. resource server는 decoder로 signature를 검증하고, `exp`, `nbf`, `iss`, `aud` 같은 claim을 검증한다. 성공하면 JWT claim을 principal과 authorities로 변환해 `Authentication`을 만든다.

서명 검증은 token의 header가 지정한 algorithm과 key id를 확인한 뒤 수행된다. JWK Set을 쓰는 경우 resource server는 issuer의 public key 목록을 가져와 `kid`에 맞는 key를 선택한다. key rotation이 있으므로 캐시와 갱신 정책이 필요하다.

JWT payload는 base64url 인코딩일 뿐 암호화가 아니다. 서명된 JWT라도 누구나 payload를 디코딩해 볼 수 있다. 따라서 주민등록번호, 비밀번호, access token 원문, 내부 secret 같은 민감정보를 claim에 넣으면 안 된다.

## 백엔드 실무 연결

모바일 앱과 SPA가 API 서버를 호출할 때 access token을 bearer header에 넣는 구조가 흔하다. API 서버는 session store를 조회하지 않고 token을 검증해 user id와 scope를 얻는다. 대신 로그아웃, 계정 정지, 권한 변경을 즉시 반영해야 하는 요구가 있으면 token blacklist, introspection, 짧은 만료 시간을 설계해야 한다.

Spring Security 문서는 OAuth2 Resource Server가 JWT decoder와 JWK Set URI를 통해 bearer token을 검증한다고 설명한다. 이 내용을 적용하면 자체 필터를 무리하게 만들기보다 표준 resource server 설정으로 issuer, audience, authority mapping을 구성할 수 있다.

Auth0와 여러 보안 기술 블로그는 JWT에 민감정보를 넣지 말고 만료와 서명 알고리즘을 엄격히 검증하라고 강조한다. 실무에서는 `alg=none` 허용 금지, issuer/audience 검증, clock skew 허용 범위, key rotation 테스트를 배포 체크리스트에 넣는다.

## 예시

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://auth.example.com
```

```java
@Bean
SecurityFilterChain api(HttpSecurity http) throws Exception {
    return http
            .sessionManagement(session -> session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .oauth2ResourceServer(oauth2 -> oauth2.jwt(Customizer.withDefaults()))
            .authorizeHttpRequests(auth -> auth
                    .requestMatchers("/api/admin/**").hasAuthority("SCOPE_admin")
                    .anyRequest().authenticated())
            .build();
}
```

## 흔한 실수

1. JWT payload를 암호화된 저장소로 착각한다.

```json
{"sub":"123","cardNo":"4111111111111111"}
```

JWS payload는 쉽게 디코딩된다. 민감정보는 claim에 넣지 않고 서버 저장소에서 권한으로 조회한다.

2. expiration을 검증하지 않는다.

```java
Jwts.parser().verifyWith(key).build().parseSignedClaims(token);
// exp 검증 예외 처리를 무시하거나 clock 정책이 없음
```

만료 token이 계속 통과하면 탈취 피해가 길어진다. `exp`, `nbf`, clock skew를 명확히 검증한다.

3. issuer와 audience를 확인하지 않는다.

다른 서비스용 token이 현재 API에서 통과할 수 있다. `iss`와 `aud`를 resource server별로 검증한다.

4. access token 만료를 너무 길게 둔다.

로그아웃과 권한 회수가 즉시 반영되지 않는다. 짧은 access token과 refresh token 재발급 정책을 함께 둔다.

## 체크 질문

- JWT의 header, payload, signature는 각각 어떤 역할을 하는가?
- 서명된 JWT payload에 민감정보를 넣으면 안 되는 이유는 무엇인가?
- Stateless access token의 장점과 폐기 어려움은 어떻게 연결되는가?
- `iss`와 `aud` claim을 검증해야 하는 이유는 무엇인가?

## 요약

JWT 기반 인증은 bearer token의 서명과 claim을 검증해 요청마다 인증 정보를 재구성하는 방식이다. 안전한 사용에는 짧은 만료, issuer/audience 검증, JWK key rotation, 민감정보 claim 금지, refresh token 전략이 필요하다.

## 참고 출처

- https://www.rfc-editor.org/rfc/rfc7519 : JWT 구조, registered claim, compact representation 개념을 반영했다.
- https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/jwt.html : Spring Security OAuth2 Resource Server의 JWT 검증, issuer/JWK 설정을 반영했다.
- https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_for_Java_Cheat_Sheet.html : JWT 보안 위험, 민감정보 claim 금지, token 저장과 만료 전략을 반영했다.

## 자체 검수

이 유닛은 JWT header/payload/signature, claim, issuer, audience, JWK, bearer resource server처럼 JWT 인증에 특화된 용어로 작성했다. 예시와 실수도 payload 민감정보, expiration 검증, issuer/audience 검증, stateless 폐기 문제에 집중되어 세션 기반 인증과 본문을 공유하지 않는다.
