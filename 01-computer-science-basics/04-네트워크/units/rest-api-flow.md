# REST API 통신 흐름

## 학습 목표

- REST API 호출이 DNS, TCP, TLS, HTTP routing, controller, service, DB, response serialization을 거치는 흐름을 설명할 수 있다.
- resource, representation, method semantics, status code, idempotency를 API 설계와 연결할 수 있다.
- 백엔드 장애 분석에서 어느 구간이 latency나 실패를 만드는지 단계별로 좁힐 수 있다.

## 핵심 개념

REST는 resource를 URI로 식별하고, HTTP method로 resource에 대한 행위를 표현하며, representation을 request/response body로 주고받는 스타일이다. REST API 실무에서는 완벽한 REST 제약 조건보다 resource 중심 URI, method semantics, status code, stateless request를 지키는 것이 중요하다.

통신 흐름은 계층적으로 이어진다. 클라이언트는 DNS로 host를 IP로 바꾸고, TCP 연결을 만들고, HTTPS라면 TLS handshake를 수행한다. 그 뒤 HTTP request를 보내고, gateway/proxy가 routing하며, 애플리케이션은 controller, validation, authentication, authorization, service, repository, DB/cache/external API를 거쳐 response를 만든다.

Idempotency는 같은 요청을 여러 번 보내도 결과가 한 번 보낸 것과 같아야 하는 성질이다. GET, PUT, DELETE는 일반적으로 idempotent하게 설계할 수 있지만 POST는 그렇지 않을 수 있다. 결제 생성처럼 POST 재시도가 필요한 API에는 idempotency key가 필요하다.

## 동작 원리

예를 들어 `POST /orders` 요청은 먼저 client SDK에서 JSON body와 header를 만든다. DNS lookup 후 TCP/TLS 연결을 확보하고 HTTP request를 전송한다. Load balancer는 path나 host 기준으로 backend pool을 고르고, application server는 route mapping으로 controller method를 찾는다.

Controller는 body를 DTO로 deserialize하고 validation을 수행한다. 인증 필터는 token이나 session을 검증하고, 인가 로직은 사용자가 해당 resource에 접근 가능한지 확인한다. Service는 transaction을 시작하고 DB insert, stock check, payment call 같은 작업을 수행한다.

응답에서는 domain result가 response DTO로 변환되고 JSON으로 serialize된다. status code와 headers가 결정되고 proxy를 거쳐 client로 돌아간다. 어느 단계에서든 timeout, validation error, auth error, DB deadlock, 외부 API 실패가 발생할 수 있으므로 trace span으로 구간을 나눠야 한다.

## 백엔드 실무 연결

REST API 장애를 볼 때 "API가 느리다"를 하나로 보지 않는다. DNS lookup, connect, TLS, request upload, server processing, DB query, external call, response download를 나눠야 한다. `curl -w`, APM trace, load balancer access log, DB slow query log를 함께 본다.

Resource URI는 client 캐시와 권한 모델에도 영향을 준다. `/users/{id}/orders`는 특정 사용자 하위 resource로 권한 검사가 명확하지만, `/orders?userId=`는 query filter 기반 접근 정책이 필요하다.

POST API 재시도는 중복 생성 위험이 있다. timeout이 발생했을 때 서버가 처리했는지 client가 모를 수 있으므로, idempotency key를 저장하고 같은 key의 재시도에는 기존 결과를 반환하는 구조가 안전하다.

## 예시

```bash
curl -w '\nlookup=%{time_namelookup} connect=%{time_connect} tls=%{time_appconnect} starttransfer=%{time_starttransfer} total=%{time_total}\n' \
  -H 'Content-Type: application/json' \
  -H 'Idempotency-Key: order_123_1' \
  -d '{"productId":10,"quantity":1}' \
  https://api.example.com/orders
```

이 명령은 REST 호출을 네트워크 구간별 시간으로 쪼갠다. `starttransfer`가 크면 서버 처리나 upstream 대기가 의심되고, `lookup`이 크면 DNS를 본다.

## 흔한 실수

- POST timeout 후 같은 요청을 무조건 재시도한다.
  ```java
  retry(() -> orderApi.createOrder(request)); // idempotency key 없이 중복 주문 위험
  ```
- resource가 아니라 동사 중심 URI만 만든다.
  ```http
  POST /createOrder
  POST /deleteOrder
  ```
- 모든 실패를 200 body로 표현해 client retry와 alert를 망친다.
  ```http
  HTTP/1.1 200 OK
  {"error":"db timeout"}
  ```

## 체크 질문

1. REST API 호출에서 DNS, TCP, TLS, HTTP, application 처리 순서는 어떻게 이어지는가?
2. POST 재시도에 idempotency key가 필요한 이유는 무엇인가?
3. resource 중심 URI와 동사 중심 URI는 client와 권한 설계에 어떤 차이를 만드는가?
4. `curl -w`의 `time_namelookup`, `time_connect`, `time_starttransfer`는 각각 어떤 구간을 보는가?

## 요약

REST API 통신은 resource와 representation을 HTTP method/status/header/body로 주고받는 흐름이며, 실제 호출은 DNS, TCP, TLS, proxy, application, DB/cache/external API 단계를 거친다. 백엔드에서는 latency를 구간별로 분해하고, idempotency, status code, auth, validation, timeout, retry를 API 계약에 포함해야 한다.

## 참고 출처

- [RFC 9110 - HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110): method semantics, status code, idempotent method 개념을 반영했다.
- [MDN - REST](https://developer.mozilla.org/en-US/docs/Glossary/REST): resource와 representation 중심의 REST 설명을 반영했다.
- [MDN - HTTP response status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status): status code 계열과 client/server error 구분을 반영했다.

## 자체 검수

이 유닛은 resource, representation, method semantics, status code, idempotency, DNS/TCP/TLS/API trace처럼 REST API 호출 흐름 전용 개념으로 구성했다. 흔한 실수도 POST 재시도, 동사 URI, 200 오류 body처럼 REST API 설계와 운영에서 직접 발생한다.
