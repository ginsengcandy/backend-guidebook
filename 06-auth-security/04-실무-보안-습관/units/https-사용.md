# HTTPS 사용

## 학습 목표

HTTPS가 HTTP 위에 TLS를 적용해 전송 중 도청과 변조를 막는 기본 보안 요구사항임을 이해한다. TLS certificate, HSTS, secure cookie, mixed content, TLS termination, internal TLS를 설명할 수 있어야 한다.

## 핵심 개념

HTTPS는 HTTP 메시지를 TLS 연결 위에서 주고받는다. TLS는 서버 인증, 암호화, 무결성 보호를 제공한다. 로그인, 토큰, 개인정보, 결제 정보는 HTTPS 없이 전송하면 네트워크 중간에서 탈취될 수 있다.

Certificate는 서버가 자신이 해당 도메인임을 증명하는 수단이다. 브라우저는 신뢰할 수 있는 CA가 서명한 인증서인지, 도메인 이름이 맞는지, 만료되지 않았는지 확인한다. 만료된 인증서는 서비스 장애가 된다.

HSTS(HTTP Strict Transport Security)는 브라우저가 해당 도메인에 HTTPS만 사용하도록 기억하게 하는 header다. 첫 접속 이후 downgrade 공격과 실수로 HTTP 링크를 여는 문제를 줄인다.

TLS termination은 로드밸런서나 ingress에서 TLS를 종료하고 내부로 HTTP를 보내는 구조다. 이 경우 외부 구간은 보호되지만 내부 구간은 별도 신뢰 경계가 된다. 민감 서비스는 내부 TLS 또는 service mesh mTLS를 검토한다.

## 동작 원리

클라이언트는 TLS handshake에서 서버 인증서를 검증하고 세션 키를 협상한다. 이후 HTTP request/response는 암호화되어 전송된다. 중간자는 내용을 읽거나 바꾸기 어렵다.

Secure cookie는 HTTPS 연결에서만 전송된다. 세션 쿠키나 refresh token cookie는 Secure와 HttpOnly를 함께 사용한다. HTTPS를 쓰지 않으면 Secure cookie가 전송되지 않아 로그인도 깨질 수 있다.

Mixed content는 HTTPS 페이지에서 HTTP 리소스를 불러오는 문제다. 브라우저가 차단하거나 보안 경고를 내며, 스크립트가 HTTP로 로드되면 페이지 보안이 깨질 수 있다.

## 백엔드 실무 연결

운영 API는 HTTP 요청을 HTTPS로 redirect하거나 아예 HTTP listener를 닫는다. 로드밸런서에서 TLS를 종료하면 애플리케이션은 `X-Forwarded-Proto`를 올바르게 인식해 redirect URL과 secure cookie를 생성해야 한다.

Mozilla TLS 가이드와 OWASP Transport Layer Protection Cheat Sheet는 안전한 TLS 버전, cipher suite, HSTS, certificate 관리 기준을 제공한다. Let's Encrypt 같은 자동화 도구는 인증서 갱신 실패를 줄이지만 모니터링이 필요하다.

## 예시

```http
Strict-Transport-Security: max-age=31536000; includeSubDomains
```

```yaml
server:
  forward-headers-strategy: framework
```

## 흔한 실수

1. 로그인 API만 HTTPS로 보호한다.

로그인 후 token과 개인정보 API도 보호되어야 한다. 전체 사이트/API에 HTTPS를 적용한다.

2. Secure cookie 없이 세션을 운영한다.

```http
Set-Cookie: JSESSIONID=abc; HttpOnly
```

HTTP 요청에 쿠키가 전송될 수 있다. Secure를 추가한다.

3. 인증서 만료 모니터링이 없다.

만료 당일 서비스 장애가 난다. 자동 갱신과 만료 알림을 둔다.

4. TLS termination 뒤 내부 HTTP를 무조건 안전하다고 본다.

내부망 침해나 잘못된 라우팅에 노출될 수 있다. 민감 구간은 internal TLS/mTLS를 검토한다.

## 체크 질문

- HTTPS가 제공하는 서버 인증, 암호화, 무결성은 각각 어떤 의미인가?
- HSTS는 어떤 downgrade 위험을 줄이는가?
- TLS termination 구조에서 애플리케이션이 forwarded proto를 알아야 하는 이유는 무엇인가?
- Secure cookie가 HTTPS와 연결되는 방식은 무엇인가?

## 요약

HTTPS는 전송 중 credential과 개인정보를 보호하는 기본 조건이다. TLS 인증서, HSTS, Secure cookie, mixed content 차단, TLS termination 이후 내부 구간 보호까지 운영 기준으로 관리해야 한다.

## 참고 출처

- https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Protection_Cheat_Sheet.html : HTTPS, TLS 설정, HSTS 보안 기준을 반영했다.
- https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Strict-Transport-Security : HSTS header 의미와 적용 방식을 반영했다.
- https://wiki.mozilla.org/Security/Server_Side_TLS : TLS 버전과 cipher suite 운영 권고를 반영했다.

## 자체 검수

이 유닛은 HTTPS, TLS certificate, HSTS, Secure cookie, TLS termination, mixed content처럼 전송 계층 보호에 특화했다. 예시와 실수도 인증서 만료, Secure cookie 누락, forwarded proto 문제에 집중되어 secret 관리 유닛과 다르다.
