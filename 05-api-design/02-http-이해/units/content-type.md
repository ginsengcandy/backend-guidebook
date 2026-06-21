# Content-Type

## 학습 목표

`Content-Type`이 HTTP body의 media type과 charset을 알려주는 header라는 점을 이해한다. `application/json`, `application/problem+json`, `multipart/form-data`, `application/x-www-form-urlencoded`, 415 Unsupported Media Type, content negotiation을 설명할 수 있어야 한다.

## 핵심 개념

`Content-Type`은 메시지 body가 어떤 media type인지 나타낸다. JSON API 요청은 `application/json`, Problem Details 응답은 `application/problem+json`, HTML form은 `application/x-www-form-urlencoded` 또는 `multipart/form-data`를 사용한다.

Media type은 type/subtype 구조를 갖는다. `application/json`에서 application은 type, json은 subtype이다. `charset=UTF-8` 같은 parameter가 붙을 수 있다. JSON은 기본적으로 Unicode 기반이지만, 실제 파서와 클라이언트 호환성을 위해 UTF-8을 일관되게 사용한다.

`Accept`와 `Content-Type`은 다르다. `Content-Type`은 내가 보내는 body 형식이고, `Accept`는 받고 싶은 응답 형식이다. 클라이언트가 `Accept: application/xml`만 보냈는데 서버가 JSON만 지원하면 406 Not Acceptable을 반환할 수 있다.

Unsupported media type은 415로 처리한다. 서버가 JSON만 받는 endpoint에 `text/plain` body가 오면 잘못된 JSON이라기보다 지원하지 않는 media type이다. body가 JSON 형식이 깨졌다면 400에 가깝다.

## 동작 원리

Spring MVC는 `Content-Type`을 보고 적절한 `HttpMessageConverter`를 선택한다. `application/json`이면 Jackson converter가 request body를 DTO로 역직렬화한다. 맞는 converter가 없으면 415 또는 binding 오류가 발생한다.

응답에서는 controller의 return value와 `Accept` header, produces 설정을 바탕으로 converter가 선택된다. `@PostMapping(consumes = "application/json", produces = "application/json")`처럼 명시하면 API 계약과 오류 처리가 선명해진다.

Multipart는 boundary parameter가 필요하다. 클라이언트가 직접 `Content-Type: multipart/form-data`만 넣고 boundary를 누락하면 서버가 파트를 파싱할 수 없다. 브라우저나 HTTP client가 boundary를 자동 설정하게 두는 편이 안전하다.

## 백엔드 실무 연결

파일 업로드 API는 metadata JSON과 파일 binary를 함께 받기 위해 multipart를 사용한다. 반면 일반 주문 생성 API는 `application/json`만 허용한다. consumes를 명시하지 않으면 잘못된 content type 요청이 예측 못 한 converter로 들어와 오류 메시지가 흐려질 수 있다.

RFC 9110은 representation metadata로 `Content-Type`을 정의한다. IANA media types registry는 표준 media type 체계를 제공한다. Spring 문서의 converter 선택 규칙을 반영하면 content type 오류와 JSON validation 오류를 분리할 수 있다.

보안 관점에서는 content sniffing을 막아야 한다. 응답에 `X-Content-Type-Options: nosniff`를 설정하면 브라우저가 선언된 content type과 다르게 해석하는 위험을 줄일 수 있다.

## 예시

```http
POST /orders
Content-Type: application/json
Accept: application/json

{"items":[{"productId":10,"quantity":1}]}
```

```java
@PostMapping(
        value = "/orders",
        consumes = MediaType.APPLICATION_JSON_VALUE,
        produces = MediaType.APPLICATION_JSON_VALUE)
public OrderResponse create(@Valid @RequestBody CreateOrderRequest request) {
    return orderService.create(request);
}
```

## 흔한 실수

1. JSON body를 보내면서 content type을 빠뜨린다.

```http
POST /orders

{"items":[]}
```

서버가 body를 JSON으로 파싱하지 못할 수 있다. `Content-Type: application/json`을 보낸다.

2. `Accept`와 `Content-Type`을 혼동한다.

```http
Accept: application/json
```

이것만으로 request body가 JSON이라는 뜻은 아니다. body가 있으면 Content-Type도 필요하다.

3. multipart boundary를 직접 잘못 지정한다.

```http
Content-Type: multipart/form-data
```

boundary가 없으면 파싱이 실패한다. HTTP client가 자동 생성하도록 한다.

4. 모든 오류를 400으로 처리한다.

지원하지 않는 media type은 415로 구분하면 클라이언트 수정 방향이 분명해진다.

## 체크 질문

- `Content-Type`과 `Accept`는 각각 어떤 방향의 형식을 말하는가?
- 400 JSON parse error와 415 Unsupported Media Type은 어떻게 다른가?
- multipart/form-data에서 boundary가 필요한 이유는 무엇인가?
- `X-Content-Type-Options: nosniff`는 어떤 위험을 줄이는가?

## 요약

Content-Type은 HTTP body의 media type을 선언하고 서버의 body parser 선택을 결정한다. JSON, Problem Details, multipart, form-urlencoded를 endpoint별로 명확히 허용하고, 오류는 400/415/406으로 구분해야 한다.

## 참고 출처

- https://www.rfc-editor.org/rfc/rfc9110 : `Content-Type`, representation metadata, content negotiation 의미를 반영했다.
- https://www.iana.org/assignments/media-types/media-types.xhtml : media type registry와 표준 type/subtype 체계를 반영했다.
- https://docs.spring.io/spring-framework/reference/web/webmvc/message-converters.html : Spring MVC converter 선택과 media type 처리 방식을 반영했다.

## 자체 검수

이 유닛은 Content-Type, media type, Accept, 415, multipart boundary, message converter처럼 body 형식 선언에 특화했다. 예시와 실수도 JSON content type 누락, Accept 혼동, boundary 누락, 415 구분 문제에 집중되어 Header 일반 문서와 다르다.
