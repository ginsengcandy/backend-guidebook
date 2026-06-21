# RequestMapping

## 학습 목표

- `@RequestMapping`과 shortcut annotation이 URL, HTTP method, header, params 조건으로 handler를 매핑한다는 점을 설명할 수 있다.
- `@GetMapping`, `@PostMapping`, path variable, query parameter, consumes/produces를 이해한다.
- 백엔드 API에서 모호한 mapping과 잘못된 HTTP method 사용을 피할 수 있다.

## 핵심 개념

`@RequestMapping`은 HTTP 요청을 Controller method에 연결하는 annotation이다. path, method, params, headers, consumes, produces 조건을 지정할 수 있다.

`@GetMapping`, `@PostMapping`, `@PutMapping`, `@PatchMapping`, `@DeleteMapping`은 HTTP method별 shortcut이다. API 의도를 method로 표현하면 client retry, cache, idempotency 정책이 명확해진다.

Path variable은 URI 경로 일부를 값으로 받는다. Query parameter는 filtering, paging, sorting처럼 resource 조회 옵션을 표현하는 데 자주 쓰인다.

## 동작 원리

Spring은 애플리케이션 시작 시 Controller method의 mapping 정보를 등록한다. 요청이 들어오면 path pattern, method, content type, accept header 조건을 비교해 가장 적합한 handler를 찾는다.

`consumes`는 요청 Content-Type 조건이고, `produces`는 응답 가능한 media type 조건이다. 조건이 맞지 않으면 415 또는 406 오류가 발생할 수 있다.

모호한 mapping이 있으면 부팅 시점이나 요청 시점에 충돌이 드러난다. 같은 path/method를 여러 method가 처리하려 하면 API 설계가 불명확하다는 신호다.

## 백엔드 실무 연결

조회는 GET, 생성은 POST, 전체 대체는 PUT, 부분 수정은 PATCH, 삭제는 DELETE로 표현하면 proxy/cache/client가 의미를 이해하기 쉽다.

검색 조건이 많아도 path에 모두 넣지 않는다. `/orders?status=PAID&from=...`처럼 query parameter가 적합한 경우가 많다.

Content negotiation이 필요한 API라면 `produces = "application/json"` 같은 조건을 명시한다. 파일 다운로드나 CSV API는 media type을 더 신중히 다룬다.

## 예시

```java
@GetMapping(value = "/orders/{orderId}", produces = "application/json")
OrderResponse getOrder(@PathVariable long orderId) {
    return orderQueryService.get(orderId);
}

@GetMapping("/orders")
List<OrderSummary> search(@RequestParam OrderStatus status,
                          @RequestParam int page) {
    return orderQueryService.search(status, page);
}
```

단건 resource는 path variable, 목록 검색 조건은 query parameter로 표현한다.

## 흔한 실수

- 모든 동작을 POST로 만든다.
  ```java
  @PostMapping("/getOrder")
  ```
- path와 query의 역할을 섞는다.
  ```java
  @GetMapping("/orders/status/PAID/page/1")
  ```
- consumes 조건 없이 여러 body 형식을 기대한다.
  ```java
  @PostMapping("/upload")
  ```

## 체크 질문

1. `@RequestMapping`에서 path 외에 어떤 조건으로 handler를 고를 수 있는가?
2. Path variable과 query parameter는 각각 어떤 요구에 적합한가?
3. consumes와 produces는 어떤 HTTP header와 연결되는가?
4. 모호한 mapping은 API 설계에서 어떤 문제를 드러내는가?

## 요약

RequestMapping은 HTTP 요청 조건을 Controller method에 매핑한다. path, method, params, headers, consumes, produces를 통해 handler를 고른다. 백엔드 API는 HTTP method 의미, path/query 역할, media type 조건을 명확히 설계해야 한다.

## 참고 출처

- [Spring Framework Reference - Mapping Requests](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-requestmapping.html): `@RequestMapping` 조건과 shortcut annotation을 반영했다.
- [Spring Framework Reference - Handler Methods](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-methods.html): handler method argument와 mapping 처리 흐름을 반영했다.
- [RFC 9110 - HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110): HTTP method 의미와 content negotiation 배경을 반영했다.

## 자체 검수

이 유닛은 RequestMapping, GetMapping, path variable, query parameter, consumes, produces, media type처럼 요청 매핑 전용 개념으로 구성했다. 예시도 단건/목록 endpoint mapping이라 Controller 책임 유닛과 구별된다.
