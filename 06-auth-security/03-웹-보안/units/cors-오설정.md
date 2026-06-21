# CORS 오설정

## 학습 목표

CORS 오설정이 브라우저의 cross-origin 응답 접근 제어를 과도하게 열어 민감 API 응답을 노출하는 문제임을 이해한다. Origin allowlist, credentials, wildcard, preflight, allowed headers/methods, environment split을 설명할 수 있어야 한다.

## 핵심 개념

CORS는 브라우저가 다른 origin의 응답을 JavaScript에 노출할지 결정하는 정책이다. 서버가 `Access-Control-Allow-Origin`으로 허용 origin을 응답하면 브라우저가 응답을 읽게 해준다.

Origin allowlist는 허용할 프론트 도메인을 명시하는 방식이다. 운영 API는 `https://app.example.com`처럼 필요한 origin만 허용해야 한다. `*`는 공개 리소스에는 가능하지만 credentials가 필요한 API에는 위험하다.

Credentials는 cookie, Authorization header, TLS client certificate 같은 인증 정보를 포함하는 요청이다. `Access-Control-Allow-Credentials: true`와 wildcard origin을 조합하면 브라우저 정책상 제한되며, 동적으로 origin을 반사하는 구현은 위험하다.

Preflight는 실제 요청 전 OPTIONS로 method/header 허용 여부를 확인하는 절차다. 개발 중 preflight 오류를 빨리 없애려고 모든 method/header를 열어두면 운영에서 공격면이 넓어진다.

## 동작 원리

브라우저는 cross-origin fetch를 보낼 때 요청이 simple request가 아니면 preflight를 수행한다. 서버가 origin, method, header를 허용하면 실제 요청을 보내고 응답을 JavaScript에 노출한다. 서버 간 호출에는 CORS가 적용되지 않는다.

취약한 서버는 요청의 Origin을 검증 없이 그대로 `Access-Control-Allow-Origin`에 반사한다. 공격자 사이트가 credential 포함 요청을 보내고 응답을 읽을 수 있게 된다.

CORS는 인증/인가가 아니다. Origin이 허용되어도 서버는 Authorization, session, CSRF, 권한 검사를 별도로 수행해야 한다.

## 백엔드 실무 연결

운영 API가 개발 편의 설정으로 `allowedOriginPatterns("*")`와 credentials true를 사용하면, 악성 사이트가 로그인 사용자의 브라우저에서 API 응답을 읽을 수 있다. 운영/개발 CORS 설정을 분리하고 배포 검증에서 localhost origin이 남아 있는지 확인한다.

MDN CORS 문서와 Fetch 표준은 origin, preflight, credentials 동작을 설명한다. OWASP HTML5 Security Cheat Sheet는 CORS를 좁은 allowlist로 제한하라고 권장한다. 이 내용을 반영해 CORS 설정은 보안 리뷰 대상이 된다.

## 예시

취약한 설정:

```java
config.setAllowedOriginPatterns(List.of("*"));
config.setAllowCredentials(true);
```

안전한 방향:

```java
config.setAllowedOrigins(List.of("https://app.example.com"));
config.setAllowedMethods(List.of("GET", "POST", "PATCH", "DELETE"));
config.setAllowedHeaders(List.of("Authorization", "Content-Type"));
config.setAllowCredentials(true);
```

## 흔한 실수

1. 요청 Origin을 그대로 반사한다.

```java
response.setHeader("Access-Control-Allow-Origin", request.getHeader("Origin"));
```

모든 사이트를 허용하는 것과 같다. allowlist 검증을 거친다.

2. 개발 origin을 운영에 남긴다.

`http://localhost:3000`이 운영 API를 읽을 수 있다. 환경별 설정을 분리한다.

3. CORS를 서버 간 보안으로 착각한다.

서버 간 HTTP client에는 브라우저 CORS가 적용되지 않는다. 인증/인가가 필요하다.

4. 모든 header와 method를 허용한다.

공격면이 넓어진다. 필요한 method와 header만 허용한다.

## 체크 질문

- CORS는 서버 인증/인가와 어떤 점에서 다른가?
- Credentials 포함 요청에서 origin allowlist가 중요한 이유는 무엇인가?
- Origin reflection 방식이 위험한 이유는 무엇인가?
- Preflight를 줄이기 위해 모든 header를 열면 어떤 문제가 생기는가?

## 요약

CORS 오설정은 브라우저가 민감 API 응답을 악성 origin에 노출하게 만들 수 있다. 운영에서는 구체 origin allowlist, 최소 method/header, credentials 정책, 환경별 설정 분리를 적용해야 한다.

## 참고 출처

- https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS : CORS origin, preflight, credentials 동작을 반영했다.
- https://fetch.spec.whatwg.org/ : Fetch 표준의 CORS protocol과 credentials 처리를 반영했다.
- https://cheatsheetseries.owasp.org/cheatsheets/HTML5_Security_Cheat_Sheet.html : CORS allowlist와 보안 설정 권고를 반영했다.

## 자체 검수

이 유닛은 CORS 오설정, wildcard origin, credentials, preflight, origin reflection처럼 CORS 설정 문제에 특화했다. 예시와 실수도 `allowedOriginPatterns("*")`, localhost 운영 잔존, 서버 간 보안 착각에 집중되어 CSRF 유닛과 구별된다.
