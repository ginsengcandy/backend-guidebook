# ExceptionHandler

## 학습 목표

- `@ExceptionHandler`와 `@ControllerAdvice`가 MVC 예외를 HTTP 응답으로 변환한다는 점을 설명할 수 있다.
- 전역 예외 처리, ProblemDetail, status mapping, domain exception을 이해한다.
- 백엔드 API에서 일관된 오류 응답을 설계할 수 있다.

## 핵심 개념

`@ExceptionHandler`는 Controller method 실행 중 발생한 예외를 처리하는 method를 지정한다. `@ControllerAdvice`는 여러 Controller에 공통 예외 처리를 적용한다.

예외 처리는 Java exception을 HTTP status와 error body로 변환하는 boundary 작업이다. `UserNotFoundException`은 404, validation 실패는 400, 인증 실패는 401, 권한 부족은 403으로 매핑한다.

Spring 6은 RFC 9457 계열의 ProblemDetail을 지원한다. 표준화된 오류 응답 구조를 사용하면 client가 오류를 일관되게 처리하기 쉽다.

## 동작 원리

Controller에서 예외가 올라오면 HandlerExceptionResolver가 처리 가능한 resolver를 찾는다. `@ExceptionHandler` method가 선택되면 status와 body를 만들어 응답한다.

더 구체적인 예외 handler가 우선된다. 넓은 `Exception.class` handler는 마지막 fallback으로 두고, domain exception과 validation exception을 구체적으로 처리한다.

Exception handler에서 예외를 모두 200으로 감싸면 HTTP 의미가 깨진다. Client retry, monitoring, gateway rule이 status code를 기반으로 동작하기 때문이다.

## 백엔드 실무 연결

API 오류 형식은 product다. field error, domain error, external dependency error를 구분하는 error code가 있으면 client와 운영자가 빠르게 대응한다.

로그 레벨도 예외 종류별로 다르게 둔다. 사용자의 잘못된 요청은 warn/debug로 충분할 수 있고, 예상치 못한 서버 오류는 error와 trace id가 필요하다.

민감 정보는 error response에 넣지 않는다. SQL, token, 내부 stack trace를 client에게 노출하면 보안 문제가 된다.

## 예시

```java
@RestControllerAdvice
class ApiExceptionHandler {
    @ExceptionHandler(OrderNotFoundException.class)
    ResponseEntity<ProblemDetail> notFound(OrderNotFoundException e) {
        ProblemDetail detail = ProblemDetail.forStatus(404);
        detail.setTitle("ORDER_NOT_FOUND");
        detail.setDetail(e.getMessage());
        return ResponseEntity.status(404).body(detail);
    }
}
```

도메인 예외를 HTTP 404와 표준 오류 body로 변환한다.

## 흔한 실수

- 모든 예외를 200 OK로 응답한다.
  ```java
  return ResponseEntity.ok(new ErrorResponse("FAIL"));
  ```
- stack trace를 client에 노출한다.
  ```json
  {"trace":"org.postgresql.util.PSQLException..."}
  ```
- `Exception.class` handler에서 모든 오류를 같은 코드로 묶는다.
  ```java
  @ExceptionHandler(Exception.class)
  ```

## 체크 질문

1. `@ControllerAdvice`는 `@ExceptionHandler`를 어떤 범위로 확장하는가?
2. Domain exception을 HTTP status로 매핑할 때 어떤 기준을 사용할 수 있는가?
3. 모든 오류를 200으로 반환하면 client와 monitoring에 어떤 문제가 생기는가?
4. Error response에서 내부 stack trace를 제거해야 하는 이유는 무엇인가?

## 요약

ExceptionHandler는 Controller 예외를 HTTP status와 body로 변환한다. 전역 처리에는 `@ControllerAdvice`를 사용하고, 구체 예외별 status와 error code를 정한다. 백엔드에서는 일관된 오류 계약, 로그 레벨, 민감 정보 제거가 중요하다.

## 참고 출처

- [Spring Framework Reference - Exceptions](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-exceptionhandler.html): `@ExceptionHandler`와 `@ControllerAdvice` 동작을 반영했다.
- [Spring Framework Reference - Error Responses](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-ann-rest-exceptions.html): ProblemDetail과 REST 오류 응답 처리를 반영했다.
- [RFC 9457 - Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457): 표준 오류 응답 구조를 반영했다.

## 자체 검수

이 유닛은 ExceptionHandler, ControllerAdvice, ProblemDetail, status mapping, domain exception, error response처럼 MVC 예외 처리 전용 개념으로 구성했다. 예시도 OrderNotFoundException을 404로 매핑하므로 Validation 유닛과 구별된다.
