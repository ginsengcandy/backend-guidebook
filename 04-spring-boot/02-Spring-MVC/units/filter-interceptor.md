# 필터와 인터셉터

## 학습 목표

- Servlet Filter와 Spring HandlerInterceptor의 실행 위치 차이를 설명할 수 있다.
- 인증, 로깅, CORS, tracing, handler 정보 접근 가능성을 구분할 수 있다.
- 백엔드에서 공통 처리 로직을 Filter와 Interceptor 중 어디에 둘지 판단할 수 있다.

## 핵심 개념

Filter는 Servlet 표준 구성 요소로 DispatcherServlet 앞에서 실행된다. 요청이 Spring MVC handler로 매핑되기 전이므로 raw request/response를 다룬다.

HandlerInterceptor는 Spring MVC 구성 요소로 handler mapping 이후 controller 호출 전후에 실행된다. `preHandle`, `postHandle`, `afterCompletion` 단계가 있다.

Filter는 security, CORS, request wrapping, trace id 생성처럼 MVC 밖에도 적용되어야 하는 처리에 적합하다. Interceptor는 controller handler 정보가 필요한 로깅, 권한 검사, locale 처리에 적합하다.

## 동작 원리

요청은 Filter chain을 먼저 지난다. Filter는 다음 filter 또는 servlet을 호출할지 결정할 수 있다. 요청 body wrapper도 이 단계에서 적용할 수 있다.

DispatcherServlet이 handler를 찾은 뒤 Interceptor의 `preHandle`이 실행된다. false를 반환하면 controller 호출을 중단한다. controller 실행 후 `postHandle`, 응답 완료 후 `afterCompletion`이 실행된다.

예외가 발생해도 `afterCompletion`은 정리 작업에 유용하다. 하지만 async request에서는 실행 시점과 thread가 달라질 수 있어 주의한다.

## 백엔드 실무 연결

Trace id 생성은 Filter가 좋다. controller mapping 전 404나 static resource 요청까지 같은 trace id를 붙일 수 있기 때문이다.

Handler method annotation 기반 권한은 Interceptor가 적합하다. 이미 어떤 controller method가 실행될지 알 수 있기 때문이다.

Request body logging은 Filter에서 wrapper 없이 stream을 읽으면 Controller가 body를 읽지 못한다. ContentCachingRequestWrapper 같은 방식을 사용한다.

## 예시

```java
class TraceFilter extends OncePerRequestFilter {
    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain chain) throws IOException, ServletException {
        MDC.put("traceId", UUID.randomUUID().toString());
        try {
            chain.doFilter(request, response);
        } finally {
            MDC.clear();
        }
    }
}
```

Filter는 MVC handler가 없더라도 모든 요청에 trace id를 부여할 수 있다.

## 흔한 실수

- Filter에서 body stream을 직접 소비한다.
  ```java
  request.getInputStream().readAllBytes();
  ```
- Handler 정보가 필요한 로직을 Filter에 둔다.
  ```java
  // 어떤 controller method인지 아직 모름
  ```
- afterCompletion이 비동기 처리에서 항상 같은 thread라고 가정한다.
  ```java
  ThreadLocal cleanup 위치 주의
  ```

## 체크 질문

1. Filter와 Interceptor는 DispatcherServlet 기준으로 어느 위치에서 실행되는가?
2. Handler method annotation을 보려면 Filter와 Interceptor 중 어디가 적합한가?
3. Request body logging에서 wrapper가 필요한 이유는 무엇인가?
4. Trace id 생성은 왜 Filter에 두는 것이 자연스러운가?

## 요약

Filter는 Servlet chain에서 DispatcherServlet 앞에 있고, Interceptor는 Spring MVC handler mapping 이후에 있다. 공통 보안/로깅/tracing을 어디에 둘지는 handler 정보 필요 여부와 MVC 바깥 요청까지 포함할지에 따라 결정한다.

## 참고 출처

- [Spring Framework Reference - Filters](https://docs.spring.io/spring-framework/reference/web/webmvc/filters.html): Servlet Filter와 Spring Web 필터 사용을 반영했다.
- [Spring Framework Reference - Handler Interceptors](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-config/interceptors.html): HandlerInterceptor 실행 단계와 용도를 반영했다.
- [Jakarta Servlet Specification](https://jakarta.ee/specifications/servlet/): Servlet Filter chain의 표준 위치를 반영했다.

## 자체 검수

이 유닛은 Filter, HandlerInterceptor, preHandle, postHandle, afterCompletion, Filter chain, request wrapper처럼 필터/인터셉터 전용 개념으로 구성했다. 예시도 trace filter라 MVC body 변환이나 argument resolver 유닛과 구별된다.
