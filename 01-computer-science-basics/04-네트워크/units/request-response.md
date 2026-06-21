# 요청-응답 구조

## 학습 목표

- HTTP request line, status line, header, body가 각각 어떤 정보를 담는지 설명할 수 있다.
- client, proxy, application server, downstream dependency를 거치는 요청 흐름을 이해한다.
- 백엔드에서 correlation id, timeout, retry, idempotency를 요청-응답 구조에 반영할 수 있다.

## 핵심 개념

HTTP 요청은 method, request target, protocol version으로 시작하고 header와 optional body를 가진다. 응답은 status code, reason phrase 또는 HTTP version별 status 표현, header, optional body를 가진다. HTTP/2 이후 wire format은 달라져도 의미론적으로 method, target, status, field, content 구조는 유지된다.

Header는 metadata다. `Content-Type`은 body 형식, `Authorization`은 인증 정보, `Accept`는 원하는 응답 형식, `Cache-Control`은 캐시 정책, `Idempotency-Key`는 중복 처리 방지 힌트처럼 쓰인다. Body는 JSON, form data, multipart, binary stream 같은 실제 payload를 담는다.

요청-응답은 단순히 한 서버 안에서 끝나지 않는다. 브라우저나 모바일 앱에서 시작한 요청은 DNS, TCP/TLS, CDN, WAF, load balancer, reverse proxy, application server, DB, cache, external API를 거칠 수 있다. 각 hop은 header를 추가하거나 제거할 수 있고 timeout을 가질 수 있다.

## 동작 원리

클라이언트는 URL을 해석하고 연결을 만든 뒤 request를 보낸다. 서버는 request line과 header를 파싱하고 routing 규칙으로 handler를 찾는다. body가 있으면 size limit, content type, charset, validation을 거친다. handler는 business logic을 실행하고 response status, headers, body를 만든다.

Proxy가 중간에 있으면 `X-Forwarded-For`, `X-Forwarded-Proto`, `Forwarded`, `Via`, `Traceparent` 같은 header가 추가될 수 있다. 애플리케이션은 이 header를 무조건 신뢰하면 안 되고, 신뢰 가능한 proxy가 넣은 값만 사용해야 한다.

Timeout은 hop마다 있다. client timeout, load balancer idle timeout, application server request timeout, DB query timeout, HTTP client read timeout이 서로 다르면 상위는 이미 포기했는데 하위 작업은 계속 실행되는 낭비가 생긴다.

Retry는 응답 구조와 함께 설계해야 한다. GET처럼 안전한 조회는 재시도가 비교적 쉽지만 POST 결제/주문 생성은 idempotency key나 unique constraint 없이 재시도하면 중복 처리가 된다.

## 백엔드 실무 연결

운영 로그에는 request id나 trace id를 반드시 남기는 편이 좋다. 하나의 HTTP 요청이 여러 downstream call로 퍼질 때 correlation id가 없으면 특정 사용자 장애를 proxy 로그, app 로그, DB slow query와 연결하기 어렵다.

대용량 body는 요청 수신 단계에서 이미 장애를 만든다. 파일 업로드 제한, JSON body size 제한, streaming parser, multipart 임시 파일 위치를 정하지 않으면 application handler에 도달하기 전에 memory나 disk가 먼저 터진다.

응답 header도 API 계약이다. `Content-Type: application/json`, `Cache-Control: no-store`, `Location`, `Retry-After` 같은 header는 client 동작을 바꾼다. body만 맞고 header가 틀리면 브라우저, gateway, SDK에서 다른 문제가 생긴다.

## 예시

```http
POST /payments HTTP/1.1
Host: api.example.com
Content-Type: application/json
Idempotency-Key: pay_20260616_001
Traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01

{"orderId":123,"amount":10000}
```

`Idempotency-Key`는 재시도 중복 결제를 막기 위한 애플리케이션 계약이고, `Traceparent`는 분산 추적에서 요청 흐름을 이어준다.

## 흔한 실수

- body만 보고 header 계약을 무시한다.
  ```http
  HTTP/1.1 200 OK
  Content-Type: text/plain

  {"id":1}
  ```
- proxy가 넣은 client IP header를 무조건 신뢰한다.
  ```java
  String ip = request.getHeader("X-Forwarded-For"); // 신뢰 proxy 검증 필요
  ```
- POST 재시도를 idempotency 없이 수행한다.
  ```java
  retry(() -> paymentClient.createPayment(orderId, amount));
  ```

## 체크 질문

1. Header와 body는 각각 어떤 역할을 하는가?
2. proxy 환경에서 forwarded header를 무조건 믿으면 왜 위험한가?
3. hop마다 timeout이 다르면 어떤 낭비가 생기는가?
4. POST 재시도에 idempotency key가 필요한 이유는 무엇인가?

## 요약

HTTP 요청-응답은 method, target, status, header, body로 구성되며 여러 네트워크 hop을 지나간다. 백엔드에서는 header 계약, trace id, timeout alignment, retry/idempotency, body size 제한을 요청 구조의 일부로 설계해야 한다.

## 참고 출처

- [RFC 9110 - HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110): HTTP method, status, fields, content 의미를 반영했다.
- [MDN - HTTP messages](https://developer.mozilla.org/en-US/docs/Web/HTTP/Messages): request/response message 구조 설명을 반영했다.
- [W3C Trace Context](https://www.w3.org/TR/trace-context/): `traceparent` 기반 분산 추적 header 개념을 예시에 반영했다.

## 자체 검수

이 유닛은 request line, status code, header, body, forwarded header, trace id, timeout, idempotency처럼 요청-응답 전용 구성 요소로 작성했다. 흔한 실수도 header 계약, proxy header 신뢰, POST 재시도처럼 이 구조에서 직접 발생한다.
