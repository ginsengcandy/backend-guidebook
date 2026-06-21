# Cache-Control

## 학습 목표

`Cache-Control`이 브라우저, CDN, 프록시, 클라이언트 캐시의 저장과 재검증 정책을 제어하는 header임을 이해한다. `max-age`, `no-store`, `no-cache`, `private`, `public`, `ETag`, `If-None-Match`, 304를 백엔드 API에 적용할 수 있어야 한다.

## 핵심 개념

`Cache-Control`은 응답 캐시 정책을 전달한다. `max-age=60`은 60초 동안 fresh하다는 뜻이고, `no-store`는 저장하지 말라는 뜻이며, `no-cache`는 저장은 가능하지만 사용 전 재검증하라는 뜻이다. 이름 때문에 `no-cache`와 `no-store`를 혼동하기 쉽다.

`public`과 `private`은 공유 캐시에 저장 가능한지를 나타낸다. 사용자별 주문 응답은 `private` 또는 `no-store`가 맞고, 공개 상품 카탈로그는 `public, max-age=...`와 CDN 캐시가 가능하다. 인증된 응답을 public으로 캐시하면 개인정보 노출 위험이 생긴다.

Validator는 캐시 재검증에 사용된다. `ETag`는 리소스 버전을 나타내는 opaque value이고, 클라이언트는 `If-None-Match`로 이전 ETag를 보낸다. 서버가 변경 없음을 확인하면 body 없이 304 Not Modified를 반환한다.

캐시는 성능 도구이자 일관성 선택이다. 긴 `max-age`는 origin 부하를 줄이지만 변경 반영이 늦어진다. 짧은 TTL과 ETag 재검증은 신선도와 부하 사이의 절충이다.

## 동작 원리

응답을 받은 캐시는 Cache-Control을 보고 저장 여부와 fresh lifetime을 계산한다. fresh한 동안은 origin에 요청하지 않고 캐시된 응답을 사용할 수 있다. stale이 되면 validator가 있으면 조건부 요청으로 재검증한다.

조건부 GET에서 클라이언트가 `If-None-Match`를 보내면 서버는 현재 ETag와 비교한다. 같으면 304를 반환하고, 다르면 200과 새 body/ETag를 반환한다. 304는 네트워크 body 비용을 줄이지만 서버 검증 로직은 여전히 실행될 수 있다.

인증된 응답은 shared cache에 특히 조심해야 한다. Authorization header가 있는 응답은 기본적으로 공유 캐시가 저장하지 않도록 다뤄지는 경우가 많지만, 명시적 public 설정이나 CDN rule이 있으면 위험해질 수 있다.

## 백엔드 실무 연결

상품 이미지, 공개 카테고리, 앱 설정 JSON은 CDN과 `public, max-age`로 큰 효과를 볼 수 있다. 반대로 `/me`, `/orders/{id}`, 결제 정보는 `Cache-Control: no-store`로 브라우저와 프록시 저장을 막는 편이 안전하다.

RFC 9111은 HTTP caching 동작과 Cache-Control directive를 정의한다. MDN은 `no-store`, `no-cache`, `private`, `public` 차이를 설명한다. 이를 적용하면 API별로 “공개/사용자별/민감” 분류를 만들고 기본 cache header를 자동화한다.

GitHub API는 ETag 기반 조건부 요청을 지원해 rate limit과 응답 비용을 줄인다. 백엔드 API에서도 변경이 드문 리소스는 ETag를 제공하면 모바일 클라이언트 트래픽을 줄일 수 있다.

## 예시

```http
HTTP/1.1 200 OK
Cache-Control: public, max-age=300
ETag: "product-123-v7"
Content-Type: application/json

{"id":"123","name":"Keyboard"}
```

```http
GET /products/123
If-None-Match: "product-123-v7"

HTTP/1.1 304 Not Modified
```

## 흔한 실수

1. 사용자별 응답을 public cache로 둔다.

```http
Cache-Control: public, max-age=600
```

주문, 프로필, 결제 정보가 공유 캐시에 저장될 수 있다. `private` 또는 `no-store`를 사용한다.

2. `no-cache`를 저장 금지로 오해한다.

`no-cache`는 재검증 필요이지 저장 금지가 아니다. 저장 자체를 막으려면 `no-store`를 사용한다.

3. ETag가 body 변경과 무관하게 고정된다.

변경된 리소스에도 304가 반환될 수 있다. ETag는 표현 버전과 함께 바뀌어야 한다.

4. 캐시 무효화 전략 없이 긴 TTL을 둔다.

상품 가격 변경이 늦게 반영될 수 있다. TTL, purge, versioned URL 중 하나를 설계한다.

## 체크 질문

- `no-cache`와 `no-store`는 어떻게 다른가?
- 사용자별 API 응답에 `public` cache를 쓰면 어떤 위험이 있는가?
- ETag와 `If-None-Match`는 어떤 재검증 흐름을 만드는가?
- 긴 `max-age`를 사용할 때 어떤 무효화 전략이 필요한가?

## 요약

Cache-Control은 HTTP 응답의 저장, 재사용, 재검증 방식을 제어한다. 공개 리소스는 TTL과 ETag로 부하를 줄이고, 사용자별·민감 응답은 private/no-store 정책으로 데이터 노출을 막아야 한다.

## 참고 출처

- https://www.rfc-editor.org/rfc/rfc9111 : HTTP caching, Cache-Control directive, validator와 304 동작을 반영했다.
- https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cache-Control : 주요 Cache-Control 지시어의 실무 의미를 반영했다.
- https://docs.github.com/en/rest/using-the-rest-api/best-practices-for-using-the-rest-api : ETag와 조건부 요청을 활용한 API 호출 최적화 사례를 반영했다.

## 자체 검수

이 유닛은 Cache-Control, max-age, no-store, no-cache, public/private, ETag, 304처럼 HTTP 캐시에 특화된 개념으로 작성했다. 예시와 실수도 사용자별 응답 캐시, ETag 갱신, TTL 무효화에 집중되어 Authorization이나 Header 일반 유닛과 다르다.
