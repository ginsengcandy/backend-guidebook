# MessageConverter

## 학습 목표

- HttpMessageConverter가 HTTP body와 Java 객체 사이의 변환을 담당한다는 점을 설명할 수 있다.
- JSON, String, byte array, multipart, media type negotiation을 이해한다.
- 백엔드에서 415/406, JSON 파싱 오류, 응답 직렬화 오류를 진단할 수 있다.

## 핵심 개념

HttpMessageConverter는 request/response body를 Java 객체와 변환하는 Spring MVC 전략 인터페이스다. Jackson converter는 JSON과 Java 객체를 변환하고, String converter는 text를 처리한다.

Converter 선택은 target type과 media type에 따라 이루어진다. 요청에서는 Content-Type, 응답에서는 Accept header와 handler return type이 중요하다.

MessageConverter는 validation과 다르다. Converter는 JSON을 DTO로 만들고, validation은 만들어진 DTO가 규칙을 만족하는지 검사한다.

## 동작 원리

`@RequestBody`가 있으면 Spring은 body를 읽을 수 있는 converter를 찾는다. Content-Type이 `application/json`이면 JSON converter가 시도된다. JSON 문법 오류나 타입 불일치가 있으면 읽기 예외가 발생한다.

`@ResponseBody`나 `@RestController` 반환 값은 write 가능한 converter를 통해 body로 쓰인다. Accept header가 `application/xml`인데 XML converter가 없으면 406이 날 수 있다.

커스텀 ObjectMapper 설정은 날짜 형식, unknown property 처리, enum 직렬화 방식에 영향을 준다. API 호환성에 직접 영향을 주므로 신중히 변경한다.

## 백엔드 실무 연결

415 Unsupported Media Type은 요청 Content-Type과 converter가 맞지 않을 때 발생한다. JSON API에는 client가 `Content-Type: application/json`을 보내야 한다.

406 Not Acceptable은 client Accept와 서버가 만들 수 있는 media type이 맞지 않을 때 발생할 수 있다. API client가 `Accept: application/xml`을 보내는데 서버는 JSON만 지원하면 문제가 된다.

날짜/시간 JSON 직렬화 정책은 클라이언트와 계약이다. `Instant`를 ISO-8601 문자열로 보낼지 epoch millis로 보낼지 변경하면 기존 client가 깨질 수 있다.

## 예시

```java
@PostMapping(consumes = "application/json", produces = "application/json")
UserResponse create(@RequestBody CreateUserRequest request) {
    return userService.create(request);
}
```

요청과 응답 모두 JSON media type을 명시한다. Converter는 DTO 읽기와 response 쓰기를 담당한다.

## 흔한 실수

- JSON 요청에 Content-Type을 누락한다.
  ```http
  POST /users

  {"email":"a@example.com"}
  ```
- ObjectMapper 설정 변경을 API breaking change로 보지 않는다.
  ```java
  mapper.disable(WRITE_DATES_AS_TIMESTAMPS);
  ```
- validation 오류와 JSON 파싱 오류를 같은 메시지로 처리한다.
  ```json
  {"message":"invalid request"}
  ```

## 체크 질문

1. HttpMessageConverter는 MVC 요청 처리에서 어떤 단계에 관여하는가?
2. Content-Type과 Accept는 converter 선택에 각각 어떻게 쓰이는가?
3. JSON 파싱 오류와 validation 오류는 왜 구분해야 하는가?
4. ObjectMapper 날짜 설정이 API 계약에 영향을 주는 이유는 무엇인가?

## 요약

MessageConverter는 HTTP body와 Java 객체 사이의 변환을 담당한다. Content-Type, Accept, target type, ObjectMapper 설정이 변환 결과를 결정한다. 백엔드에서는 415/406, 파싱 오류, 직렬화 오류, 날짜/enum 표현 변경을 API 계약 관점에서 관리해야 한다.

## 참고 출처

- [Spring Framework Reference - HTTP Message Conversion](https://docs.spring.io/spring-framework/reference/web/webmvc/message-converters.html): HttpMessageConverter 구조와 기본 converter를 반영했다.
- [Spring Framework Reference - @RequestBody](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-methods/requestbody.html): request body 읽기와 converter 적용을 반영했다.
- [Jackson Databind Documentation](https://github.com/FasterXML/jackson-databind): JSON 직렬화/역직렬화 설정이 API 표현에 영향을 준다는 배경을 반영했다.

## 자체 검수

이 유닛은 HttpMessageConverter, Content-Type, Accept, ObjectMapper, 415, 406, serialization, deserialization처럼 메시지 변환 전용 개념으로 구성했다. 예시도 JSON consumes/produces와 converter 선택이라 RequestBody/ResponseBody보다 변환 전략에 초점을 둔다.
