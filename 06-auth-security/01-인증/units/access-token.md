# Access Token

## 학습 목표

Access Token이 보호 API 호출 권한을 증명하는 짧은 수명의 credential임을 이해한다. Bearer token, scope, audience, TTL, storage, revocation 한계, token leakage 대응을 설명할 수 있어야 한다.

## 핵심 개념

Access Token은 API 서버가 요청자의 권한을 확인할 때 사용하는 credential이다. Bearer token이면 토큰을 가진 사람이 권한을 행사할 수 있으므로, 비밀번호처럼 보호해야 한다. 보통 Authorization header로 전송한다.

TTL은 access token 보안의 핵심이다. 만료가 짧으면 탈취 피해 시간이 줄지만 재발급 빈도가 늘어난다. 만료가 길면 UX는 좋지만 계정 정지와 권한 변경 반영이 늦다.

Scope와 audience는 토큰 사용 범위를 제한한다. `orders:read` scope만 있는 토큰은 주문 조회만 가능해야 하고, `aud=order-api` 토큰은 payment-api에서 거절되어야 한다. 범위 제한이 없으면 하나의 토큰 탈취가 여러 API 피해로 번진다.

Storage는 클라이언트 유형별로 다르다. 브라우저 localStorage는 XSS에 약하고, cookie는 CSRF 고려가 필요하다. 모바일은 OS secure storage를 사용하고, 서버 간 호출은 secret manager와 memory 보관을 우선한다.

## 동작 원리

로그인 또는 OAuth flow가 성공하면 인증 서버는 access token을 발급한다. API 서버는 요청의 token을 검증하고 scope/audience를 확인한 뒤 principal을 구성한다. 만료된 token이면 401을 반환하고 클라이언트는 refresh flow를 수행한다.

Access token은 일반적으로 stateless 검증 또는 introspection 검증 중 하나를 사용한다. JWT는 서버가 서명 검증으로 자체 확인하고, opaque token은 authorization server에 introspection을 요청한다. JWT는 빠르지만 즉시 폐기가 어렵고, opaque token은 중앙 제어가 쉽지만 네트워크 의존이 생긴다.

로그아웃 시 access token을 즉시 무효화하려면 denylist나 introspection 기반 active flag가 필요하다. 그렇지 않으면 만료 전까지 유효할 수 있으므로 TTL을 짧게 둔다.

## 백엔드 실무 연결

외부 파트너에게 발급하는 access token은 scope와 audience를 강하게 제한해야 한다. 주문 조회 파트너가 결제 취소 API까지 호출할 수 있으면 권한 설계 실패다. scope 변경은 감사 로그와 승인 절차를 거쳐야 한다.

OAuth 2.0 RFC와 Bearer Token RFC는 access token과 bearer 사용 방식을 정의한다. OWASP는 token을 URL에 넣지 말고 로그에 남기지 말라고 권고한다. 이를 반영해 API gateway와 애플리케이션 로그에서 Authorization header를 마스킹한다.

## 예시

```http
GET /orders
Authorization: Bearer <access-token>
```

```json
{
  "sub": "user-123",
  "aud": "order-api",
  "scope": "orders:read orders:cancel",
  "exp": 1781625600
}
```

## 흔한 실수

1. Access token을 URL에 넣는다.

```http
GET /orders?token=abc
```

로그와 referer에 남는다. Authorization header를 사용한다.

2. Audience 없는 공용 토큰을 발급한다.

탈취 시 여러 API에 재사용될 수 있다. 대상 API를 claim 또는 introspection 응답에 포함한다.

3. TTL을 너무 길게 둔다.

권한 회수와 로그아웃 반영이 늦다. refresh token과 짧은 access token을 조합한다.

4. Scope를 서버에서 검증하지 않는다.

토큰이 유효해도 API별 권한이 없을 수 있다. endpoint별 scope 검사를 수행한다.

## 체크 질문

- Access token과 refresh token의 역할은 어떻게 다른가?
- Bearer token이 탈취되면 왜 즉시 위험한가?
- Audience와 scope는 각각 어떤 피해 범위를 줄이는가?
- JWT access token과 opaque access token의 trade-off는 무엇인가?

## 요약

Access Token은 보호 API 호출 권한을 증명하는 짧은 수명 credential이다. 안전한 설계는 Authorization header 전송, scope/audience 제한, 짧은 TTL, 로그 마스킹, 저장 위치 보호를 포함한다.

## 참고 출처

- https://www.rfc-editor.org/rfc/rfc6749 : OAuth 2.0 access token 역할과 발급 흐름을 반영했다.
- https://www.rfc-editor.org/rfc/rfc6750 : Bearer token 사용 방식과 보안 고려사항을 반영했다.
- https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_for_Java_Cheat_Sheet.html : token 저장과 유출 방지 관점을 반영했다.

## 자체 검수

이 유닛은 access token, bearer, scope, audience, TTL, opaque/JWT 검증처럼 API 호출 credential에 특화했다. 예시와 실수도 URL token, audience 누락, scope 검증 누락을 다뤄 refresh token 문서와 초점이 다르다.
