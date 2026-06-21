# Header

## 학습 목표

HTTP header가 요청/응답 본문 밖에서 메타데이터와 제어 정보를 전달하는 구조임을 이해한다. `Accept`, `Content-Type`, `Authorization`, `Cache-Control`, `ETag`, `X-Request-Id`, hop-by-hop header와 end-to-end header 차이를 설명할 수 있어야 한다.

## 핵심 개념

HTTP header field는 이름과 값으로 구성된다. RFC 9110은 field가 메시지에 대한 metadata를 전달한다고 설명한다. `Content-Type`은 body 형식, `Accept`는 클라이언트가 원하는 응답 media type, `Authorization`은 인증 정보, `Cache-Control`은 캐시 정책을 담는다.

End-to-end header는 최종 수신자까지 전달되어야 하고, hop-by-hop header는 한 연결 구간에서만 의미가 있다. `Connection` header로 지정된 값은 프록시를 지나며 제거되어야 한다. 백엔드가 프록시 뒤에 있을 때 이 차이를 모르면 잘못된 연결 제어 정보를 애플리케이션 로직에 사용하게 된다.

Custom header는 추적, 멱등성, 기능 플래그에 쓰인다. `X-Request-Id`, `Traceparent`, `Idempotency-Key`가 대표적이다. 다만 표준화된 header가 있으면 그것을 우선 사용하고, custom header는 이름과 보안 의미를 문서화해야 한다.

Header는 대소문자를 구분하지 않는다. `Content-Type`과 `content-type`은 같은 field name이다. 하지만 값은 header별 규칙을 따른다. 구현에서 header name을 case-sensitive map처럼 다루면 프록시나 클라이언트별 차이로 버그가 생긴다.

## 동작 원리

클라이언트는 요청 line 뒤에 header를 보내고, 빈 줄 뒤에 body를 보낸다. 서버는 header를 먼저 읽어 인증, content negotiation, body parser 선택, cache 조건 평가를 수행한다. body를 읽기 전에 거절할 수 있는 요청은 header 단계에서 빠르게 차단할 수 있다.

프록시와 로드밸런서는 header를 추가하거나 수정할 수 있다. `X-Forwarded-For`, `X-Forwarded-Proto`, `Forwarded`는 원래 클라이언트 IP와 scheme을 전달한다. 애플리케이션이 이 값을 신뢰하려면 신뢰할 수 있는 프록시에서 온 요청인지 확인해야 한다.

Header 크기에는 서버와 프록시 제한이 있다. 큰 JWT, 많은 cookie, 긴 custom metadata가 들어가면 431 Request Header Fields Too Large 또는 gateway 오류가 발생할 수 있다. 인증 token 크기와 cookie 개수를 관리해야 한다.

## 백엔드 실무 연결

API 서버에서 `X-Request-Id` 또는 W3C `traceparent`를 모든 로그에 넣으면 장애 문의를 특정 요청 로그와 trace로 연결할 수 있다. ingress가 request id를 생성하고, Spring filter가 MDC에 넣고, 응답 header로 다시 내려주면 클라이언트도 같은 값을 보관할 수 있다.

RFC 9110은 header field의 의미와 connection-specific field 처리를 정의한다. W3C Trace Context는 `traceparent`와 `tracestate`를 표준화한다. 이 내용을 반영하면 임의 `X-Trace-Id`만 쓰기보다 observability 도구와 호환되는 header를 우선 검토한다.

실무 보안에서는 `X-Forwarded-For`를 그대로 사용자 IP로 믿으면 안 된다. 외부 클라이언트가 직접 보낸 값을 조작할 수 있으므로, reverse proxy에서 기존 값을 정리하고 애플리케이션은 trusted proxy 체인만 신뢰해야 한다.

## 예시

```http
GET /orders/123 HTTP/1.1
Host: api.example.com
Accept: application/json
Authorization: Bearer eyJ...
Traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-00
```

## 흔한 실수

1. Header name을 대소문자 구분으로 처리한다.

```java
request.getHeader("authorization");
```

Servlet API는 보통 처리해주지만 직접 map을 만들 때 문제가 생긴다. header name은 case-insensitive로 다룬다.

2. `X-Forwarded-For` 첫 값을 무조건 사용자 IP로 믿는다.

공격자가 header를 조작할 수 있다. trusted proxy에서 정리된 값만 사용한다.

3. JWT에 너무 많은 claim을 넣어 header가 커진다.

프록시 header size 제한에 걸릴 수 있다. token에는 최소 claim만 넣는다.

4. custom header를 문서화하지 않는다.

클라이언트가 언제 어떤 값을 보내야 하는지 알 수 없다. 필수 여부, 형식, 보안 의미를 OpenAPI에 명시한다.

## 체크 질문

- End-to-end header와 hop-by-hop header는 어떻게 다른가?
- `Accept`와 `Content-Type`은 각각 무엇을 표현하는가?
- `X-Forwarded-For`를 신뢰할 때 어떤 조건이 필요한가?
- Header 크기 제한이 JWT 설계에 영향을 주는 이유는 무엇인가?

## 요약

HTTP header는 인증, 형식 협상, 캐시, 추적, 연결 제어를 담는 메시지 메타데이터다. 표준 header 의미를 지키고, 프록시가 추가하는 header의 신뢰 경계와 크기 제한을 이해해야 안정적인 백엔드 API를 만들 수 있다.

## 참고 출처

- https://www.rfc-editor.org/rfc/rfc9110 : HTTP field, connection-specific header, 표준 header 의미를 반영했다.
- https://www.w3.org/TR/trace-context/ : `traceparent`, `tracestate` 기반 분산 추적 header를 반영했다.
- https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers : 주요 HTTP header의 용도와 브라우저 동작을 참고했다.

## 자체 검수

이 유닛은 header field, Accept, Content-Type, Authorization, hop-by-hop, X-Forwarded-For, traceparent처럼 HTTP header에 특화된 내용으로 작성했다. 예시와 실수도 header case, 프록시 신뢰, header size, custom header 문서화에 집중되어 Body나 Cache-Control 유닛과 다르다.
