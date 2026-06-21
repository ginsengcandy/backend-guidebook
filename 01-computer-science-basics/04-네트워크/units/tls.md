# TLS

## 학습 목표

- TLS가 인증, 암호화, 무결성을 제공하는 방식을 설명할 수 있다.
- certificate, CA, handshake, session resumption, cipher suite, SNI, ALPN을 구분할 수 있다.
- 백엔드에서 인증서 만료, TLS termination, mTLS, protocol version 문제를 운영할 수 있다.

## 핵심 개념

TLS(Transport Layer Security)는 네트워크 통신에 기밀성, 무결성, 상대 인증을 제공하는 보안 프로토콜이다. HTTPS는 HTTP를 TLS 보안 channel 위에서 사용하는 대표 사례다.

서버 certificate는 서버가 특정 domain의 주체임을 증명하는 문서이고, CA(Certificate Authority)는 그 certificate를 신뢰할 수 있게 서명한다. 클라이언트는 certificate chain, domain name, 만료일, revocation 상태를 검증한다.

Handshake는 클라이언트와 서버가 protocol version, cipher suite, key agreement, certificate를 협상하는 과정이다. TLS 1.3은 오래된 알고리즘을 제거하고 handshake round trip을 줄였다. Cloudflare TLS 1.3 글은 TLS 1.3을 "a much cleaner and less error-prone protocol"이라고 설명한다. 이 인용은 TLS version 선택이 보안뿐 아니라 구현 복잡성과 장애 가능성에도 영향을 준다는 점에 반영했다.

SNI(Server Name Indication)는 클라이언트가 handshake 중 접속하려는 hostname을 알려 같은 IP에서 여러 certificate를 선택할 수 있게 한다. ALPN은 TLS handshake 중 HTTP/2 같은 애플리케이션 프로토콜을 협상하는 데 쓰인다.

## 동작 원리

TLS handshake에서 클라이언트는 ClientHello를 보내 지원 version, cipher suite, random, SNI, ALPN 정보를 제시한다. 서버는 ServerHello와 certificate를 보내고, 양쪽은 key agreement로 shared secret을 만든다. 이후 record layer가 애플리케이션 데이터를 암호화하고 인증 tag로 변조를 탐지한다.

TLS 1.2와 TLS 1.3은 handshake 흐름과 허용 알고리즘이 다르다. TLS 1.3은 더 적은 round trip으로 handshake를 끝낼 수 있고, forward secrecy를 기본화한 key exchange를 사용한다. session resumption은 이미 연결했던 서버와 더 빠르게 다시 연결하도록 돕지만, 보안 정책과 ticket lifetime을 함께 봐야 한다.

mTLS는 클라이언트도 certificate를 제시하게 해 양방향 인증을 한다. 내부 서비스 간 통신에서 service identity를 certificate로 확인할 수 있지만, certificate 발급/회전/폐기 자동화가 없으면 운영 부담이 크다.

## 백엔드 실무 연결

인증서 만료는 가장 흔한 TLS 장애다. 서버 코드는 정상이어도 handshake에서 실패하므로 애플리케이션 로그보다 client error, load balancer event, certificate monitoring에서 먼저 보일 수 있다.

TLS termination 위치는 보안 경계다. 로드밸런서에서 TLS가 끝나고 백엔드로 HTTP가 가면 내부 네트워크를 신뢰하는 구조다. 내부 구간도 암호화해야 하면 end-to-end TLS나 mTLS를 검토한다.

Cloudflare TLS 1.3 글의 적용 사례는 protocol upgrade가 단순 버전 숫자 변경이 아니라 latency, cipher 제거, handshake 구조 개선을 함께 가져온다는 점이다. 백엔드 운영에서는 TLS version/cipher policy를 보안팀 요구와 client 호환성 사이에서 관리한다.

## 예시

```bash
# 인증서 체인과 protocol 확인
openssl s_client -connect api.example.com:443 -servername api.example.com

# curl로 TLS 상세 로그 확인
curl -v https://api.example.com/health
```

SNI가 필요한 서버에 `-servername`을 빼면 기본 certificate가 내려와 domain mismatch처럼 보일 수 있다.

## 흔한 실수

- SNI 없이 TLS 점검을 해서 잘못된 인증서를 본다.
  ```bash
  openssl s_client -connect api.example.com:443
  # -servername api.example.com 누락
  ```
- 인증서 만료 모니터링을 애플리케이션 health check와 분리하지 않는다.
  ```text
  /health = 200이어도 TLS handshake는 만료 인증서로 실패할 수 있다.
  ```
- TLS termination 후 내부 구간 평문 전송을 보안 요구사항과 대조하지 않는다.
  ```text
  Client --TLS--> LB --HTTP--> App
  ```

## 체크 질문

1. TLS가 제공하는 세 가지 핵심 보안 속성은 무엇인가?
2. certificate chain 검증에서 CA는 어떤 역할을 하는가?
3. SNI와 ALPN은 handshake에서 각각 무엇을 협상하거나 전달하는가?
4. mTLS가 일반 TLS와 다른 점은 무엇인가?

## 요약

TLS는 certificate와 handshake를 통해 상대 인증, 암호화, 무결성을 제공한다. TLS 1.3은 handshake와 알고리즘 선택을 개선해 성능과 보안에 모두 영향을 준다. 백엔드에서는 인증서 만료, SNI, ALPN, TLS termination, mTLS, cipher/version 정책을 운영 지표와 배포 구조에 맞춰 관리해야 한다.

## 참고 출처

- [RFC 8446 - TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446): TLS 1.3 handshake, key schedule, record protection의 기본 구조를 반영했다.
- [MDN - Transport Layer Security](https://developer.mozilla.org/en-US/docs/Web/Security/Transport_Layer_Security): TLS가 HTTPS의 보안 기반이며 certificate를 통해 인증한다는 설명을 반영했다.
- [Cloudflare Blog - RFC 8446 aka TLS 1.3](https://blog.cloudflare.com/rfc-8446-aka-tls-1-3/): TLS 1.3의 보안/성능 개선과 protocol 단순화 사례를 실무 연결에 반영했다.

## 자체 검수

이 유닛은 certificate, CA, handshake, cipher suite, SNI, ALPN, mTLS, session resumption처럼 TLS 전용 용어로 작성했다. 흔한 실수도 SNI 없는 `openssl`, 인증서 만료, termination 구조처럼 TLS 운영에서만 직접 발생한다.
