# ResponseEntity

## 학습 목표

- ResponseEntity가 HTTP status, header, body를 명시적으로 구성하는 타입임을 설명할 수 있다.
- Location, Cache-Control, ETag, empty body, created/noContent 응답을 이해한다.
- 백엔드에서 응답 status와 header를 API 계약으로 다룰 수 있다.

## 핵심 개념

ResponseEntity는 HTTP 응답 전체를 표현하는 Spring 타입이다. Body뿐 아니라 status code와 header를 함께 지정할 수 있다.

단순히 객체를 반환하면 기본 status 200과 body 직렬화가 적용된다. 생성 성공에는 201 Created와 Location header, 삭제 성공에는 204 No Content처럼 더 정확한 응답이 필요할 수 있다.

Header는 client 동작을 바꾼다. `Location`은 생성된 resource 위치, `Cache-Control`은 캐싱 정책, `ETag`는 조건부 요청, `Retry-After`는 재시도 시점을 표현한다.

## 동작 원리

Controller method가 ResponseEntity를 반환하면 Spring은 그 안의 status/header/body를 사용해 HTTP response를 만든다. Body가 있으면 MessageConverter가 직렬화한다.

`ResponseEntity.created(uri).body(body)`는 201과 Location header를 함께 만든다. `noContent().build()`는 body 없는 204 응답을 만든다.

ResponseEntity를 남용하면 Controller가 장황해질 수 있다. 항상 같은 status/body라면 객체 반환과 `@ResponseStatus`가 더 단순할 수 있다.

## 백엔드 실무 연결

POST로 resource를 생성했다면 생성된 URI를 Location header로 내려주면 client가 후속 조회를 쉽게 할 수 있다.

비동기 처리 요청은 202 Accepted가 더 적합할 수 있다. 요청을 받았지만 아직 완료되지 않았다는 의미를 status로 표현한다.

삭제 API가 성공했는데 반환할 body가 없다면 204가 명확하다. 200과 빈 JSON을 습관적으로 반환할 필요는 없다.

## 예시

```java
@PostMapping("/users")
ResponseEntity<UserResponse> create(@Valid @RequestBody CreateUserRequest request) {
    UserResponse response = userService.create(request);
    URI location = URI.create("/users/" + response.id());
    return ResponseEntity.created(location).body(response);
}
```

생성 성공을 201 Created와 Location header로 표현한다.

## 흔한 실수

- 생성 성공에도 항상 200을 반환한다.
  ```java
  return ResponseEntity.ok(response);
  ```
- 204 응답에 body를 넣는다.
  ```java
  return ResponseEntity.noContent().body(response);
  ```
- header 의미를 body field로만 대체한다.
  ```json
  {"location":"/users/1"}
  ```

## 체크 질문

1. ResponseEntity가 일반 객체 반환보다 더 명시적인 부분은 무엇인가?
2. 201 Created와 Location header는 어떤 상황에 적합한가?
3. 202 Accepted와 204 No Content는 각각 어떤 의미인가?
4. Header를 API 계약으로 다뤄야 하는 이유는 무엇인가?

## 요약

ResponseEntity는 HTTP status, header, body를 명시적으로 구성한다. 생성, 삭제, 비동기 접수, 캐싱, 조건부 요청처럼 HTTP 의미를 정확히 표현해야 할 때 유용하다. 백엔드 API는 body뿐 아니라 status와 header까지 계약으로 설계해야 한다.

## 참고 출처

- [Spring Framework Reference - ResponseEntity](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-methods/responseentity.html): ResponseEntity 반환 방식과 status/header/body 구성을 반영했다.
- [RFC 9110 - HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110): 201, 202, 204와 header 의미를 반영했다.
- [Spring Framework API - ResponseEntity](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/http/ResponseEntity.html): builder method와 타입 역할을 반영했다.

## 자체 검수

이 유닛은 ResponseEntity, status, header, Location, Cache-Control, ETag, 201/202/204처럼 HTTP 응답 구성 전용 개념으로 구성했다. 예시도 생성 URI와 Location header라 ExceptionHandler나 Controller 유닛과 구별된다.
