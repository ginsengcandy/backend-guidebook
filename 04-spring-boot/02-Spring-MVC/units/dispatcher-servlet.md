# DispatcherServlet

## 학습 목표

- DispatcherServlet이 Spring MVC의 Front Controller로 요청을 받아 적절한 handler로 전달한다는 점을 설명할 수 있다.
- HandlerMapping, HandlerAdapter, ViewResolver, HandlerExceptionResolver의 역할을 이해한다.
- 백엔드에서 요청이 Controller에 도달하기 전후의 MVC 파이프라인을 진단할 수 있다.

## 핵심 개념

DispatcherServlet은 Spring MVC의 중심 Servlet이다. 모든 HTTP 요청을 먼저 받아 handler를 찾고, handler adapter로 실행하고, 결과를 response로 변환한다. Spring 공식 문서는 DispatcherServlet이 shared algorithm으로 request processing workflow를 제공한다고 설명한다.

HandlerMapping은 요청 URL, HTTP method, header 조건 등을 보고 실행할 handler를 찾는다. `@RequestMapping` 기반 controller method가 대표 handler다.

HandlerAdapter는 찾은 handler를 실제로 호출한다. Controller method의 argument를 준비하고 return value를 처리하는 과정이 여기에 연결된다.

HandlerExceptionResolver는 handler 실행 중 발생한 예외를 응답으로 변환한다. `@ExceptionHandler`, `@ControllerAdvice`가 이 흐름에 참여한다.

## 동작 원리

요청은 Servlet container에서 Filter chain을 통과한 뒤 DispatcherServlet에 도달한다. DispatcherServlet은 HandlerMapping으로 handler를 찾고, interceptor preHandle을 실행하고, HandlerAdapter로 controller method를 호출한다.

Controller method의 `@RequestBody`는 MessageConverter로 역직렬화되고, `@Valid`는 validation을 수행한다. 반환 값은 ReturnValueHandler와 MessageConverter를 거쳐 JSON response가 된다.

예외가 발생하면 HandlerExceptionResolver가 처리 가능한 resolver를 찾는다. 처리되면 오류 response가 만들어지고, 처리되지 않으면 Servlet container 오류 흐름으로 넘어간다.

## 백엔드 실무 연결

404가 발생하면 controller method가 실행되지 않았을 가능성이 있다. HandlerMapping 조건, path, HTTP method, context path, trailing slash를 확인한다.

415 Unsupported Media Type은 handler는 찾았지만 Content-Type에 맞는 MessageConverter가 없거나 요청 body 형식이 맞지 않을 때 발생할 수 있다.

공통 로그나 인증은 DispatcherServlet 전의 Filter에서 처리할지, handler를 찾은 뒤 Interceptor에서 처리할지 구분해야 한다.

## 예시

```text
Client
 -> Filter
 -> DispatcherServlet
 -> HandlerMapping
 -> HandlerInterceptor
 -> HandlerAdapter
 -> Controller
 -> MessageConverter
 -> Response
```

이 흐름을 알면 오류가 controller mapping 문제인지, body 변환 문제인지, exception handling 문제인지 좁힐 수 있다.

## 흔한 실수

- 모든 오류가 Controller 안에서 발생했다고 생각한다.
  ```text
  404: HandlerMapping 단계에서 handler를 못 찾았을 수 있음
  ```
- Filter와 Interceptor 실행 위치를 혼동한다.
  ```java
  // Filter는 DispatcherServlet 앞, Interceptor는 handler mapping 뒤
  ```
- MessageConverter 오류를 business validation 오류로 착각한다.
  ```json
  {"amount":"abc"}
  ```

## 체크 질문

1. DispatcherServlet이 Front Controller라고 불리는 이유는 무엇인가?
2. HandlerMapping과 HandlerAdapter는 각각 어떤 역할을 하는가?
3. Filter와 Interceptor는 MVC 흐름에서 어느 위치에 있는가?
4. 404, 415, validation error는 MVC 파이프라인의 어떤 지점에서 발생할 수 있는가?

## 요약

DispatcherServlet은 Spring MVC 요청 처리의 중심이다. HandlerMapping, HandlerAdapter, HandlerExceptionResolver, MessageConverter가 함께 요청을 Controller로 보내고 응답으로 변환한다. 백엔드에서는 오류 status를 MVC 파이프라인 단계별로 나눠 진단해야 한다.

## 참고 출처

- [Spring Framework Reference - DispatcherServlet](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-servlet.html): DispatcherServlet의 request processing workflow를 반영했다.
- [Spring Framework Reference - Handler Mapping](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-servlet/handlermapping.html): HandlerMapping과 Interceptor 역할을 반영했다.
- [Spring Framework Reference - MVC Config](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-config.html): MessageConverter, argument resolver 등 MVC 구성 요소를 반영했다.

## 자체 검수

이 유닛은 DispatcherServlet, Front Controller, HandlerMapping, HandlerAdapter, HandlerExceptionResolver, MessageConverter처럼 MVC 중심 서블릿 전용 개념으로 구성했다. 예시도 요청 처리 파이프라인 단계라 Controller나 DTO 유닛과 구별된다.
