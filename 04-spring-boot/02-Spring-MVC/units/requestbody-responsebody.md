# RequestBody / ResponseBody

## 학습 목표

- `@RequestBody`와 `@ResponseBody`가 HTTP body와 Java 객체 변환에 관여한다는 점을 설명할 수 있다.
- HttpMessageConverter, Content-Type, Accept, serialization, deserialization을 이해한다.
- 백엔드에서 JSON body 변환 오류와 validation 오류를 구분할 수 있다.

## 핵심 개념

`@RequestBody`는 HTTP request body를 Java 객체로 역직렬화한다. JSON 요청은 보통 Jackson 기반 MessageConverter가 DTO로 변환한다.

`@ResponseBody`는 Java 객체를 HTTP response body로 직렬화한다. `@RestController`는 모든 handler method에 `@ResponseBody`가 붙은 것처럼 동작한다.

Content-Type은 요청 body 형식을 나타내고, Accept는 클라이언트가 원하는 응답 형식을 나타낸다. MessageConverter는 이 media type을 보고 변환 가능 여부를 판단한다.

## 동작 원리

요청이 들어오면 Spring은 `Content-Type: application/json`에 맞는 converter를 찾는다. converter가 body를 읽어 DTO를 만든다. JSON 문법 오류나 타입 불일치가 있으면 validation 전 단계에서 변환 예외가 난다.

응답에서는 return value와 Accept header를 보고 converter를 선택한다. 객체를 JSON으로 쓸 수 없거나 순환 참조가 있으면 serialization 오류가 발생한다.

Body는 한 번 읽히는 stream이다. Filter나 interceptor에서 request body를 먼저 읽으면 Controller에서 다시 읽지 못할 수 있다. logging filter는 wrapper를 사용해야 한다.

## 백엔드 실무 연결

400 오류라도 원인이 다를 수 있다. JSON 파싱 실패, 타입 변환 실패, Bean Validation 실패를 구분해 error code와 메시지를 설계한다.

대용량 request body는 메모리와 timeout에 영향을 준다. 파일 업로드는 JSON body가 아니라 multipart/streaming으로 처리하고 size limit을 둔다.

응답 직렬화에서 entity를 그대로 반환하면 lazy loading, 순환 참조, 민감 정보 노출이 발생할 수 있다. DTO로 변환한다.

## 예시

```java
@PostMapping("/orders")
OrderResponse create(@RequestBody CreateOrderRequest request) {
    return orderService.create(request.toCommand());
}
```

요청 JSON은 `CreateOrderRequest`로 역직렬화되고, 반환 객체는 JSON body로 직렬화된다.

## 흔한 실수

- Content-Type 없이 JSON body를 보낸다.
  ```http
  POST /orders

  {"productId":1}
  ```
- request body를 Filter에서 먼저 읽어버린다.
  ```java
  request.getInputStream().readAllBytes();
  ```
- Entity를 response body로 직접 반환한다.
  ```java
  return orderEntity;
  ```

## 체크 질문

1. `@RequestBody` 변환과 Bean Validation은 어떤 순서로 일어나는가?
2. Content-Type과 Accept는 각각 어떤 방향의 body 형식을 나타내는가?
3. Request body stream을 여러 번 읽기 어려운 이유는 무엇인가?
4. Entity 직렬화가 순환 참조와 lazy loading 문제를 만들 수 있는 이유는 무엇인가?

## 요약

`@RequestBody`와 `@ResponseBody`는 HTTP body와 Java 객체 사이의 변환을 담당한다. HttpMessageConverter가 Content-Type과 Accept를 기준으로 serialization/deserialization을 수행한다. 백엔드에서는 파싱 오류, validation 오류, body size, DTO 변환을 분리해서 다뤄야 한다.

## 참고 출처

- [Spring Framework Reference - @RequestBody](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-methods/requestbody.html): request body 변환 흐름을 반영했다.
- [Spring Framework Reference - @ResponseBody](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-methods/responsebody.html): response body 직렬화 흐름을 반영했다.
- [Spring Framework Reference - Message Converters](https://docs.spring.io/spring-framework/reference/web/webmvc/message-converters.html): HttpMessageConverter와 media type 기반 변환을 반영했다.

## 자체 검수

이 유닛은 RequestBody, ResponseBody, HttpMessageConverter, Content-Type, Accept, serialization, deserialization처럼 body 변환 전용 개념으로 구성했다. 예시도 JSON DTO 변환이라 DTO 설계나 validation 유닛과 구별된다.
