# CORS

## 학습 목표

- Same-Origin Policy와 CORS의 관계를 설명할 수 있다.
- Origin, preflight, Access-Control-Allow-Origin, credentials, allowed methods/headers를 구분할 수 있다.
- 백엔드에서 브라우저 CORS 오류와 서버 인증/인가 오류를 분리해 진단할 수 있다.

## 핵심 개념

Same-Origin Policy는 브라우저가 한 origin의 script가 다른 origin의 응답을 마음대로 읽지 못하게 막는 보안 정책이다. Origin은 scheme, host, port 조합이다. `https://api.example.com`과 `https://www.example.com`은 host가 달라 다른 origin이다.

CORS(Cross-Origin Resource Sharing)는 서버가 특정 cross-origin 요청을 허용한다고 브라우저에 알려주는 HTTP header 기반 메커니즘이다. CORS는 서버 간 통신을 막는 기능이 아니다. curl이나 backend server-to-server call은 브라우저의 CORS 정책을 적용받지 않는다.

단순 요청이 아니면 브라우저는 preflight OPTIONS 요청을 먼저 보낸다. 서버는 `Access-Control-Allow-Origin`, `Access-Control-Allow-Methods`, `Access-Control-Allow-Headers` 등으로 실제 요청 허용 여부를 답한다.

credentials가 포함되는 요청은 더 엄격하다. cookie나 Authorization 정보를 포함하려면 client는 credentials 옵션을 켜고, 서버는 `Access-Control-Allow-Credentials: true`를 보내야 한다. 이때 `Access-Control-Allow-Origin: *`는 credentials와 함께 사용할 수 없다.

## 동작 원리

브라우저 JavaScript가 다른 origin으로 요청을 만들면 브라우저가 CORS 필요 여부를 판단한다. 단순 요청이면 실제 요청을 보내고 응답 header를 검사한다. preflight가 필요하면 OPTIONS 요청으로 method/header 사용 가능 여부를 먼저 확인한다.

서버가 실제 비즈니스 로직은 성공시켜도 CORS header가 없으면 브라우저는 JavaScript에 응답을 노출하지 않는다. 네트워크 탭에는 200이 보이는데 console에는 CORS error가 보일 수 있다. 이것은 서버 처리가 실패했다는 뜻이 아니라 브라우저가 응답 접근을 차단했다는 뜻일 수 있다.

Proxy와 gateway가 CORS header를 덮어쓰거나 OPTIONS를 애플리케이션까지 전달하지 않는 경우도 흔하다. CORS는 애플리케이션 코드, gateway route, security filter, CDN cache가 함께 관여한다.

## 백엔드 실무 연결

SPA가 `https://www.example.com`에서 뜨고 API가 `https://api.example.com`이면 CORS 설정이 필요하다. 인증 cookie를 쓰면 `SameSite=None; Secure`, `Access-Control-Allow-Credentials: true`, fetch `credentials: "include"`가 함께 맞아야 한다.

개발 환경에서는 `localhost:3000`과 `localhost:8080`도 port가 달라 다른 origin이다. 운영 CORS 설정을 넓게 열지 말고 개발 origin만 별도로 허용하는 profile을 둔다.

CORS 오류를 인증 실패로 착각하면 시간을 많이 잃는다. 먼저 OPTIONS preflight 응답 status와 CORS header를 보고, 그다음 실제 요청의 401/403을 확인한다.

## 예시

```http
OPTIONS /api/orders HTTP/1.1
Origin: https://www.example.com
Access-Control-Request-Method: POST
Access-Control-Request-Headers: content-type,authorization
```

```http
HTTP/1.1 204 No Content
Access-Control-Allow-Origin: https://www.example.com
Access-Control-Allow-Methods: POST
Access-Control-Allow-Headers: content-type,authorization
Access-Control-Allow-Credentials: true
```

이 preflight 응답은 특정 origin, method, header, credentials 사용을 허용한다.

## 흔한 실수

- credentials 요청에 wildcard origin을 쓴다.
  ```http
  Access-Control-Allow-Origin: *
  Access-Control-Allow-Credentials: true
  ```
- OPTIONS 요청을 인증 필터에서 막는다.
  ```java
  if (!authenticated) return 401; // preflight도 막아버림
  ```
- 서버 간 호출 실패를 CORS 문제로 착각한다.
  ```bash
  curl https://api.example.com/orders # 브라우저 CORS와 무관
  ```

## 체크 질문

1. Origin은 어떤 세 요소로 구성되는가?
2. preflight 요청은 언제 필요하고 어떤 method를 사용하는가?
3. credentials 요청에서 wildcard origin이 안 되는 이유는 무엇인가?
4. CORS는 브라우저 보안 정책인데, 서버 간 호출에는 왜 적용되지 않는가?

## 요약

CORS는 브라우저가 cross-origin 응답을 JavaScript에 노출할지 결정하기 위해 서버의 허용 header를 확인하는 메커니즘이다. Origin, preflight, allowed method/header, credentials, cookie SameSite 정책이 함께 맞아야 한다. 백엔드에서는 OPTIONS 처리, gateway header, 인증 필터, 환경별 origin 설정을 함께 봐야 한다.

## 참고 출처

- [MDN - Cross-Origin Resource Sharing](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS): CORS의 header, preflight, credentials 동작을 반영했다.
- [Fetch Standard - CORS protocol](https://fetch.spec.whatwg.org/#http-cors-protocol): 브라우저 fetch와 CORS protocol 동작 기준을 반영했다.
- [MDN - Same-origin policy](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy): scheme/host/port 기반 origin 정의와 SOP 배경을 반영했다.

## 자체 검수

이 유닛은 Origin, Same-Origin Policy, preflight, Access-Control-Allow-Origin, credentials, OPTIONS처럼 CORS 전용 용어로 구성했다. 흔한 실수도 wildcard+credentials, OPTIONS 인증 차단, 서버 간 호출 오해처럼 CORS에서만 직접 의미가 있다.
