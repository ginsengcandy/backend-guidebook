# Controller

## 학습 목표

- Controller가 HTTP 요청을 애플리케이션 use case로 연결하는 entry point임을 설명할 수 있다.
- `@Controller`, `@RestController`, request DTO, response DTO, service 호출 책임을 구분할 수 있다.
- 백엔드에서 Controller에 비즈니스 로직이 과도하게 들어가는 문제를 피할 수 있다.

## 핵심 개념

Controller는 HTTP layer의 adapter다. URL, method, header, query parameter, body를 받아 애플리케이션 service에 command/query로 전달하고, 결과를 HTTP response로 변환한다.

`@Controller`는 view rendering과 함께 사용할 수 있고, `@RestController`는 `@Controller`와 `@ResponseBody`를 결합해 return value를 HTTP body로 직렬화한다. REST API 서버에서는 `@RestController`가 일반적이다.

Controller의 책임은 HTTP 입출력이다. 인증 principal 추출, request DTO validation, service 호출, response status 결정이 핵심이다. 주문 취소 가능 여부 같은 도메인 규칙은 service/domain으로 내려보낸다.

## 동작 원리

DispatcherServlet이 handler method를 찾으면 HandlerAdapter가 Controller method argument를 준비한다. `@PathVariable`, `@RequestParam`, `@RequestBody`, 인증 principal 등이 resolver를 통해 채워진다.

Controller method가 객체를 반환하면 MessageConverter가 JSON으로 변환한다. `ResponseEntity`를 반환하면 status와 header를 명시할 수 있다.

Controller에서 예외가 발생하면 `@ExceptionHandler`나 `@ControllerAdvice`가 처리할 수 있다. 따라서 Controller는 실패를 억지로 모두 try/catch하지 않고 의미 있는 예외로 흐르게 할 수 있다.

## 백엔드 실무 연결

Controller가 두꺼워지면 HTTP 테스트 없이 비즈니스 규칙을 검증하기 어려워진다. Service와 domain method로 분리하면 단위 테스트가 쉬워진다.

Request DTO를 entity로 직접 받으면 외부 API 계약과 내부 persistence 모델이 결합된다. Controller는 API 전용 DTO를 받고 service command로 변환한다.

Controller는 transaction boundary가 되기보다 application service가 transaction을 갖는 편이 일반적이다. HTTP adapter와 use case orchestration을 분리한다.

## 예시

```java
@RestController
@RequestMapping("/orders")
class OrderController {
    private final CancelOrderService cancelOrderService;

    @PostMapping("/{orderId}/cancel")
    ResponseEntity<Void> cancel(@PathVariable long orderId,
                                @AuthenticationPrincipal UserPrincipal user) {
        cancelOrderService.cancel(new CancelOrderCommand(orderId, user.id()));
        return ResponseEntity.noContent().build();
    }
}
```

Controller는 path/auth 정보를 command로 만들고 service를 호출한다. 취소 규칙은 service/domain으로 위임한다.

## 흔한 실수

- Controller에 도메인 규칙을 직접 넣는다.
  ```java
  if (order.getStatus() == SHIPPED) return badRequest();
  ```
- Entity를 request/response로 직접 사용한다.
  ```java
  @PostMapping UserEntity create(@RequestBody UserEntity user) { }
  ```
- Controller마다 같은 try/catch를 반복한다.
  ```java
  try { ... } catch (Exception e) { return status(500); }
  ```

## 체크 질문

1. Controller의 책임과 application service의 책임은 어떻게 다른가?
2. `@RestController`는 `@Controller`와 어떤 차이가 있는가?
3. Entity를 API DTO로 직접 쓰면 어떤 결합이 생기는가?
4. 예외 처리를 Controller마다 반복하지 않는 방법은 무엇인가?

## 요약

Controller는 HTTP 요청을 use case로 연결하는 adapter다. API DTO를 받고 service를 호출하며 response status/body를 만든다. 비즈니스 규칙과 transaction orchestration을 Controller에 몰아넣지 않고 service/domain으로 분리해야 테스트와 변경이 쉬워진다.

## 참고 출처

- [Spring Framework Reference - Annotated Controllers](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller.html): `@Controller`, handler method, argument/return value 처리 설명을 반영했다.
- [Spring Framework Reference - REST Controllers](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-methods/responsebody.html): `@ResponseBody`와 JSON body 변환을 반영했다.
- [Spring Framework Reference - Exceptions](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-exceptionhandler.html): Controller 예외 처리 흐름을 반영했다.

## 자체 검수

이 유닛은 Controller, RestController, HTTP adapter, request DTO, response DTO, service 호출 책임처럼 Controller 전용 개념으로 구성했다. 예시도 주문 취소 endpoint라 DispatcherServlet 파이프라인보다 Controller 책임에 초점을 둔다.
