# 내부 API 권한

## 학습 목표

내부 API도 네트워크 위치만으로 신뢰해서는 안 되며 서비스 간 인증과 권한 검사가 필요하다는 점을 이해한다. mTLS, service account, OAuth client credentials, API gateway, network policy, header spoofing 방어를 설명할 수 있어야 한다.

## 핵심 개념

내부 API는 사용자 브라우저가 직접 호출하지 않고 서비스 간 통신에 쓰이는 API다. 내부망에 있다고 해서 안전한 것은 아니다. SSRF, 침해된 서비스, 잘못된 방화벽 설정으로 내부 API가 호출될 수 있다.

Service account는 사용자 대신 서비스 정체성을 나타내는 계정이다. 주문 서비스가 결제 서비스의 내부 API를 호출할 때 `order-service`라는 principal로 인증하고, 필요한 scope만 가진다.

mTLS는 클라이언트와 서버가 서로 인증서를 검증하는 방식이다. 서비스 mesh나 내부 gateway에서 서비스 정체성을 강하게 검증할 수 있다. 단, 인증서 발급/회전/폐기 운영이 필요하다.

OAuth client credentials flow는 서버 간 호출에서 client id/secret 또는 private key로 access token을 발급받는 방식이다. token에는 audience와 scope를 넣어 어떤 API를 호출할 수 있는지 제한한다.

## 동작 원리

내부 요청은 네트워크 정책으로 접근 가능한 출발지를 제한하고, 애플리케이션 계층에서 서비스 identity를 검증한다. gateway가 사용자 정보를 header로 전달한다면 외부에서 들어온 동일 header를 제거하고, 내부 서명 또는 mTLS로 gateway를 신뢰한다.

서비스는 받은 token의 issuer, audience, scope, subject를 확인한다. `inventory-service` token으로 `refund:approve` scope가 없으면 거절한다. 내부 API도 401/403을 명확히 반환하고 audit log를 남긴다.

Secret 회전도 필요하다. client secret이나 mTLS certificate가 유출되면 서비스 간 권한이 탈취된다. short-lived token, cert rotation, secret manager를 사용한다.

## 백엔드 실무 연결

주문 서비스가 내부 환불 API를 호출할 수 있으면 침해된 주문 서비스가 대량 환불을 만들 수 있다. 내부 API도 `REFUND_CREATE_INTERNAL` 같은 scope와 rate limit, 감사 로그를 둬야 한다. “내부망이라 괜찮다”는 가정은 zero trust 관점과 맞지 않는다.

NIST Zero Trust Architecture는 네트워크 위치만으로 신뢰하지 않고 지속적으로 identity와 policy를 검증하는 접근을 설명한다. OAuth 2.0 client credentials와 SPIFFE/SPIRE 문서는 서비스 identity와 mTLS 기반 인증 모델을 제공한다.

## 예시

```http
POST /internal/refunds
Authorization: Bearer <service-access-token>
X-Request-Id: req-123
```

```json
{
  "sub": "order-service",
  "aud": "payment-api",
  "scope": "refund:create",
  "exp": 1781622900
}
```

## 흔한 실수

1. 내부망 IP만 보고 허용한다.

SSRF나 침해된 내부 서비스가 호출할 수 있다. 서비스 identity와 scope를 확인한다.

2. `X-User-Id` header를 그대로 신뢰한다.

```http
X-User-Id: admin
```

외부에서 위조할 수 있다. gateway에서 서명하거나 외부 header를 제거한다.

3. 하나의 service token에 모든 scope를 준다.

침해 시 피해가 커진다. 서비스별 최소 scope와 audience를 적용한다.

4. Client secret을 코드에 박아둔다.

```yaml
client-secret: hardcoded-secret
```

저장소 유출 위험이 있다. secret manager와 rotation을 사용한다.

## 체크 질문

- 내부 API도 인증과 인가가 필요한 이유는 무엇인가?
- mTLS와 OAuth client credentials는 각각 어떤 방식으로 서비스 identity를 증명하는가?
- Header spoofing을 막으려면 gateway에서 무엇을 해야 하는가?
- Service token에 audience와 scope를 넣는 이유는 무엇인가?

## 요약

내부 API는 네트워크 위치가 아니라 서비스 identity와 policy로 보호해야 한다. mTLS, service account, client credentials token, scope/audience, network policy, header spoofing 방어를 함께 적용해야 내부 침해 확산을 줄일 수 있다.

## 참고 출처

- https://www.nist.gov/publications/zero-trust-architecture : 네트워크 위치에 의존하지 않는 zero trust 원칙을 반영했다.
- https://www.rfc-editor.org/rfc/rfc6749 : OAuth 2.0 client credentials flow와 access token 개념을 반영했다.
- https://spiffe.io/docs/latest/spiffe-about/overview/ : SPIFFE 기반 service identity와 workload 인증 모델을 반영했다.

## 자체 검수

이 유닛은 내부 API, service account, mTLS, client credentials, audience/scope, header spoofing처럼 서비스 간 권한에 특화했다. 예시와 실수도 내부망 IP 신뢰, X-User-Id 위조, hardcoded client secret 문제를 다뤄 사용자 권한 문서와 다르다.
