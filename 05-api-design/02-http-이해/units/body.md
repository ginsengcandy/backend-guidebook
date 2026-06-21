# Body

## 학습 목표

HTTP body가 요청 또는 응답의 표현 데이터를 담는 영역이며 method, status code, content negotiation과 함께 해석된다는 점을 이해한다. JSON body, empty body, streaming body, request size limit, body 재읽기 문제를 설명할 수 있어야 한다.

## 핵심 개념

HTTP message body는 header 뒤 빈 줄 다음에 오는 payload다. JSON API에서는 request body에 생성/수정 입력을, response body에 리소스 표현이나 에러 정보를 담는다. body의 의미는 `Content-Type`과 method/status code에 따라 해석된다.

모든 요청에 body가 자연스러운 것은 아니다. GET body는 표준에서 절대 금지된 것은 아니지만 의미가 불명확하고 중간 프록시/클라이언트 호환성이 나쁘다. 조회 조건은 query parameter나 명시적 search resource로 설계하는 편이 안전하다.

Empty body도 계약이다. 204 No Content 응답에는 body가 없어야 하고, DELETE 성공 응답이나 idempotent update 응답에서 자주 사용된다. 클라이언트가 항상 JSON을 기대하면 204에서 파싱 오류가 생길 수 있다.

Streaming body는 큰 파일 업로드/다운로드나 서버 이벤트에 사용된다. 일반 JSON body처럼 메모리에 모두 올리면 OOM 위험이 있으므로 streaming parser, multipart 처리, size limit, backpressure를 고려한다.

## 동작 원리

서버는 `Content-Length` 또는 transfer encoding을 바탕으로 body를 읽는다. Spring MVC는 `HttpMessageConverter`가 body stream을 DTO로 변환한다. body stream은 보통 한 번 읽으면 소비되므로 filter에서 raw body를 읽으면 controller에서 다시 못 읽는 문제가 생길 수 있다.

Request size limit은 여러 계층에서 적용된다. Nginx, API gateway, Tomcat, Spring multipart 설정이 각각 제한을 가질 수 있다. 가장 앞단에서 너무 큰 요청을 차단해야 애플리케이션 메모리를 보호할 수 있다.

응답 body는 status와 함께 의미를 가진다. 201은 생성된 리소스 표현을 담을 수 있고, 202는 비동기 작업 접수 상태를 담을 수 있다. 4xx/5xx body는 에러 표준 schema를 사용해 클라이언트가 실패를 처리하게 한다.

## 백엔드 실무 연결

대용량 CSV 업로드 API에서 body를 `byte[]`로 모두 받으면 요청 몇 개만으로 힙이 찰 수 있다. multipart streaming, 임시 파일 저장, 파일 크기 제한, virus scan, 비동기 처리 상태 리소스를 함께 설계해야 한다.

RFC 9110은 content와 representation metadata 관계를 정의한다. Spring Framework 문서는 message converter가 body를 객체로 변환한다고 설명한다. 이 내용을 적용하면 controller DTO binding 실패와 content type 오류를 구분해 400/415로 처리할 수 있다.

실무 로깅에서는 request/response body 전체를 로그에 남기면 개인정보와 비용 문제가 생긴다. 특히 로그인, 결제, 파일 업로드 body는 마스킹하거나 샘플링해야 한다.

## 예시

```http
POST /orders HTTP/1.1
Content-Type: application/json
Content-Length: 71

{"items":[{"productId":10,"quantity":2}],"shippingAddressId":7}
```

```http
HTTP/1.1 204 No Content
```

## 흔한 실수

1. GET body에 검색 조건을 넣는다.

```http
GET /orders/search
Content-Type: application/json

{"status":"PAID"}
```

프록시와 클라이언트 호환성이 떨어진다. query parameter 또는 POST search resource를 사용한다.

2. body를 filter에서 읽고 다시 사용할 수 있다고 믿는다.

```java
String raw = request.getReader().lines().collect(joining());
filterChain.doFilter(request, response);
```

stream이 소비되어 controller binding이 실패할 수 있다. caching wrapper를 사용한다.

3. 업로드 크기 제한을 애플리케이션 뒤쪽에만 둔다.

큰 body가 이미 네트워크와 메모리를 소모한다. gateway/web server에서 먼저 제한한다.

4. 204 응답에 JSON body를 넣는다.

204는 body가 없는 응답이다. 본문이 필요하면 200을 사용한다.

## 체크 질문

- Body의 해석에 `Content-Type`이 필요한 이유는 무엇인가?
- GET body가 실무 API에서 피해야 할 선택인 이유는 무엇인가?
- Request body stream을 한 번 읽으면 어떤 문제가 생길 수 있는가?
- 대용량 body 처리에서 size limit을 여러 계층에 두는 이유는 무엇인가?

## 요약

HTTP body는 실제 표현 데이터를 담지만 method, status, content type과 함께 해석된다. JSON DTO, 빈 응답, 대용량 스트림, body 로깅과 크기 제한을 명확히 설계해야 API가 안전하게 동작한다.

## 참고 출처

- https://www.rfc-editor.org/rfc/rfc9110 : HTTP content, representation, message body 의미를 반영했다.
- https://docs.spring.io/spring-framework/reference/web/webmvc/message-converters.html : Spring MVC `HttpMessageConverter`가 body를 변환하는 구조를 반영했다.
- https://owasp.org/www-project-application-security-verification-standard/ : 요청 크기 제한과 민감정보 노출 방지 보안 관점을 반영했다.

## 자체 검수

이 유닛은 message body, Content-Length, streaming, empty body, request size limit, body stream 재읽기처럼 HTTP body 전용 내용을 다룬다. 예시와 실수도 GET body, 204 body, filter body 소비, 대용량 업로드 제한에 집중되어 header 유닛과 구별된다.
