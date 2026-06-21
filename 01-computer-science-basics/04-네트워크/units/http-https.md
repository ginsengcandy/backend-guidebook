# HTTP / HTTPS

## 학습 목표

- HTTP message, method, status code, header, body의 역할을 설명할 수 있다.
- HTTPS가 HTTP 위에 TLS를 더해 인증, 암호화, 무결성을 제공한다는 점을 이해한다.
- 백엔드에서 redirect, mixed content, proxy termination, absolute URL 생성 문제를 진단할 수 있다.

## 핵심 개념

HTTP는 클라이언트와 서버가 request와 response message를 주고받는 애플리케이션 프로토콜이다. request에는 method, target URI, headers, optional body가 있고 response에는 status code, headers, optional body가 있다.

HTTP method는 의도를 표현한다. GET은 조회, POST는 처리 요청이나 생성, PUT은 대체, PATCH는 부분 수정, DELETE는 삭제에 자주 쓰인다. RFC 9110은 method semantics와 status code 의미를 정의한다.

HTTPS는 HTTP message를 TLS로 보호해 전송한다. 클라이언트는 서버 certificate를 검증하고, handshake로 암호화 key를 합의한 뒤 HTTP를 암호화된 channel 안에서 주고받는다. HTTPS는 "HTTP와 다른 API 설계 방식"이 아니라 transport 보안이 추가된 HTTP 사용이다.

기술 블로그 사례로 Cloudflare의 TLS 1.3 글은 TLS 1.3을 두고 "faster and more secure"라고 소개한다. 이 글의 적용점은 HTTPS가 단순히 암호화만이 아니라 handshake round trip과 cipher suite 선택이 latency와 보안 posture에 영향을 준다는 점이다.

## 동작 원리

HTTP/1.1은 하나의 TCP connection에서 request/response를 순서대로 주고받고 keep-alive로 연결을 재사용할 수 있다. HTTP/2는 하나의 connection 안에서 여러 stream을 multiplexing해 head-of-line blocking을 줄인다. HTTP/3는 QUIC 위에서 동작해 transport 계층 특성이 달라진다.

HTTPS 접속은 DNS resolution, TCP connection, TLS handshake, HTTP request/response 순서로 진행된다. TLS termination이 load balancer나 reverse proxy에서 끝나면 백엔드 애플리케이션은 내부 HTTP로 요청을 받을 수도 있다. 이때 `X-Forwarded-Proto`나 `Forwarded` header를 올바르게 처리하지 않으면 애플리케이션이 자기 요청을 HTTP로 착각한다.

HTTP status code는 서버가 처리 결과를 표현하는 계약이다. 2xx는 성공, 3xx는 redirection, 4xx는 client error, 5xx는 server error다. 같은 실패라도 validation 실패는 400 계열, 인증 부족은 401, 권한 부족은 403, 서버 dependency 장애는 5xx로 분리해야 client retry 정책이 안정된다.

## 백엔드 실무 연결

로드밸런서가 HTTPS를 종료하고 애플리케이션에 HTTP로 전달하는 구조에서는 redirect URL 생성이 자주 깨진다. 앱이 내부 scheme만 보고 `http://` redirect를 만들면 브라우저는 mixed content나 insecure redirect를 만난다.

Cloudflare TLS 1.3 글은 TLS handshake를 줄이는 것이 사용자 체감 성능에 연결된다는 사례다. 백엔드 실무에서는 certificate 자동 갱신, TLS version/cipher 정책, HTTP keep-alive, proxy TLS termination 위치가 latency와 운영 안정성에 영향을 준다.

API client는 status code를 기반으로 retry 여부를 결정한다. 400 validation error를 500으로 보내면 client가 불필요하게 재시도하고, 503에 `Retry-After`가 없으면 장애 상황에서 thundering herd가 커질 수 있다.

## 예시

```bash
curl -v https://api.example.com/users/1
curl -I https://api.example.com/health
curl -L -v http://api.example.com/login
```

`curl -v`는 DNS, TCP, TLS, HTTP header 흐름을 한 번에 확인하기 좋다. redirect가 `http://`로 떨어지면 proxy scheme 전달을 점검한다.

## 흔한 실수

- HTTPS 뒤 proxy 환경에서 scheme을 잘못 판단한다.
  ```java
  String callback = request.getScheme() + "://example.com/callback";
  // proxy 뒤에서는 X-Forwarded-Proto 처리가 필요할 수 있다.
  ```
- 모든 오류를 200 또는 500으로 반환한다.
  ```json
  {"success": false, "error": "validation failed"}
  ```
- HTTP를 HTTPS로 redirect하면서 HSTS, mixed content 영향을 고려하지 않는다.
  ```nginx
  return 301 https://$host$request_uri;
  ```

## 체크 질문

1. HTTPS는 HTTP와 어떤 관계인가?
2. TLS termination이 proxy에서 끝나면 애플리케이션은 어떤 header를 신뢰해야 할 수 있는가?
3. 401과 403, 400과 500을 구분해야 하는 이유는 무엇인가?
4. TLS handshake 비용은 API latency에 어느 구간으로 반영되는가?

## 요약

HTTP는 request/response message와 method/status/header/body로 구성된 애플리케이션 프로토콜이다. HTTPS는 TLS로 HTTP 전송을 보호한다. 백엔드에서는 TLS termination, forwarded header, redirect URL, status code 계약, keep-alive와 protocol version을 함께 봐야 한다.

## 참고 출처

- [RFC 9110 - HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110): HTTP method, status code, message semantics를 반영했다.
- [MDN - An overview of HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Overview): HTTP request/response와 headers/body 구성 설명을 반영했다.
- [Cloudflare Blog - RFC 8446 aka TLS 1.3](https://blog.cloudflare.com/rfc-8446-aka-tls-1-3/): TLS 1.3이 성능과 보안 양쪽에 영향을 준다는 기술 블로그 사례를 HTTPS 실무 연결에 반영했다.

## 자체 검수

이 유닛은 method, status code, header, body, HTTPS, TLS termination, redirect, forwarded header처럼 HTTP/HTTPS 전용 개념으로 구성했다. 흔한 실수도 proxy 뒤 scheme 판단과 status code 계약처럼 이 주제에 직접 연결된다.
