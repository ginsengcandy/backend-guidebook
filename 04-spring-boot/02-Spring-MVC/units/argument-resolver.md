# ArgumentResolver

## 학습 목표

- HandlerMethodArgumentResolver가 Controller method parameter를 해석해 값을 제공하는 확장 지점임을 설명할 수 있다.
- `@PathVariable`, `@RequestParam`, `@RequestBody`, 인증 principal 같은 argument resolution 흐름을 이해한다.
- 백엔드에서 반복되는 사용자/context 추출을 custom argument resolver로 분리할 수 있다.

## 핵심 개념

ArgumentResolver는 Controller method의 parameter 값을 만들어 주는 MVC 확장 지점이다. Spring MVC는 기본 resolver를 통해 path variable, query parameter, request body, model attribute, principal 등을 채운다.

Custom resolver를 만들면 특정 annotation이나 parameter type을 감지해 값을 주입할 수 있다. 예를 들어 `@CurrentUser UserId userId`를 controller parameter로 받을 수 있다.

ArgumentResolver는 HTTP adapter 계층의 편의 기능이다. 비즈니스 규칙을 resolver에 넣으면 controller 밖에서 재사용하기 어렵다.

## 동작 원리

HandlerAdapter는 controller method 호출 전 parameter 목록을 순회한다. 각 resolver의 `supportsParameter`가 true인 resolver를 찾고, `resolveArgument`로 값을 만든다.

Resolver 순서가 중요할 수 있다. 너무 넓은 조건을 가진 custom resolver는 기본 resolver를 가로채 예상치 못한 parameter 처리 오류를 만들 수 있다.

Resolver가 request body를 직접 읽으면 MessageConverter와 충돌할 수 있다. Body 처리는 `@RequestBody` 흐름에 맡기고, resolver는 header, attribute, security context 같은 정보를 다루는 것이 안전하다.

## 백엔드 실무 연결

인증된 사용자 ID를 모든 controller에서 반복 추출하면 코드가 지저분해진다. SecurityContext에서 user id를 꺼내는 resolver를 두면 endpoint는 use case 입력에 집중할 수 있다.

Tenant ID, request id, locale 같은 request context도 resolver 후보가 될 수 있다. 단, 값이 없거나 권한이 없는 경우 어떤 예외와 status로 처리할지 명확히 한다.

Custom resolver는 web layer에 속한다. Service method parameter에 자동 주입되는 것이 아니다. Service에는 명시적으로 command에 담아 넘긴다.

## 예시

```java
@GetMapping("/me/orders")
List<OrderSummary> myOrders(@CurrentUser UserId userId) {
    return orderQueryService.findByUser(userId);
}
```

`@CurrentUser` resolver가 security context에서 user id를 꺼내 controller parameter에 넣는다.

## 흔한 실수

- Resolver에 비즈니스 권한 규칙을 넣는다.
  ```java
  if (!user.canCancel(order)) ...
  ```
- 너무 넓은 supportsParameter를 작성한다.
  ```java
  return true;
  ```
- Service에서도 argument resolver가 동작할 거라 생각한다.
  ```java
  service.cancel(@CurrentUser UserId userId);
  ```

## 체크 질문

1. HandlerMethodArgumentResolver는 Controller 호출 전 어떤 일을 하는가?
2. Custom resolver가 반복 controller 코드를 줄일 수 있는 예시는 무엇인가?
3. Resolver에 비즈니스 규칙을 넣으면 어떤 계층 문제가 생기는가?
4. `supportsParameter`를 좁게 작성해야 하는 이유는 무엇인가?

## 요약

ArgumentResolver는 Controller method parameter를 해석해 값을 제공하는 MVC 확장 지점이다. 인증 사용자, tenant, request context처럼 HTTP 요청에서 파생되는 값을 반복 없이 주입할 수 있다. 하지만 web layer 편의 기능이므로 도메인 규칙이나 service 주입과 혼동하면 안 된다.

## 참고 출처

- [Spring Framework API - HandlerMethodArgumentResolver](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/method/support/HandlerMethodArgumentResolver.html): resolver interface의 supports/resolveArgument 계약을 반영했다.
- [Spring Framework Reference - Method Arguments](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-methods/arguments.html): 기본 controller method argument 종류를 반영했다.
- [Spring Framework Reference - MVC Config](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-config/advanced-java.html): custom argument resolver 등록 방식을 반영했다.

## 자체 검수

이 유닛은 HandlerMethodArgumentResolver, supportsParameter, resolveArgument, CurrentUser, request context처럼 argument resolver 전용 개념으로 구성했다. 예시도 인증 사용자 parameter 주입이라 Filter/Interceptor나 DTO 유닛과 다르다.
