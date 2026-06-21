# Redirect

## 학습 목표

Redirect가 서버가 클라이언트에게 다른 URI로 이동하라고 지시하는 HTTP 응답임을 이해한다. 301, 302, 303, 307, 308, Location header, method preservation, OAuth redirect, open redirect 위험을 설명할 수 있어야 한다.

## 핵심 개념

Redirect 응답은 3xx 상태 코드와 `Location` header를 사용한다. 클라이언트는 Location이 가리키는 URI로 후속 요청을 보낼 수 있다. 영구 이동은 301/308, 임시 이동은 302/307, POST 후 결과 조회 이동은 303이 자주 사용된다.

Method preservation이 중요하다. 302는 역사적 이유로 일부 클라이언트가 POST를 GET으로 바꿔 따라갈 수 있다. 307과 308은 method와 body를 유지하도록 명시한다. 결제 승인 POST를 다른 URI로 redirect할 때 method 변경 여부를 모르면 중복이나 실패가 생긴다.

`Location`은 절대 URI 또는 상대 참조가 될 수 있다. 외부 URL을 허용하면 open redirect 공격이 생길 수 있다. 로그인 후 `redirectUrl` parameter를 받을 때 허용 도메인 또는 내부 path만 허용해야 한다.

Redirect는 API와 브라우저 UX에서 다르게 쓰인다. 브라우저 로그인, OAuth authorization code flow에는 redirect가 핵심이지만, JSON API에서는 클라이언트가 3xx를 자동 follow할지, Authorization header를 유지할지 환경별로 다르므로 신중해야 한다.

## 동작 원리

서버가 3xx와 Location을 반환하면 HTTP client는 정책에 따라 자동으로 follow한다. 브라우저는 보통 follow하고 주소창을 바꾼다. API client는 redirect follow를 끄거나 횟수를 제한할 수 있다.

POST 후 303을 반환하면 클라이언트는 Location에 대해 GET을 수행한다. 이 패턴은 form submission 후 새로고침 중복 제출을 줄이는 PRG(Post/Redirect/Get)에 쓰인다. 307/308은 원래 method를 유지해야 하므로 다른 의미다.

Authorization header는 cross-origin redirect에서 제거될 수 있다. 민감 header가 다른 origin으로 전달되면 위험하므로 많은 client가 제한한다. API 설계에서 인증이 필요한 redirect chain은 피하는 편이 안전하다.

## 백엔드 실무 연결

OAuth 로그인에서는 인증 서버가 사용자 동의 후 `redirect_uri`로 authorization code를 붙여 돌려보낸다. 이때 등록된 redirect URI와 정확히 매칭하지 않으면 code 탈취가 가능하다. 백엔드가 임의 redirect URI를 받아 그대로 Location에 넣는 것은 위험하다.

RFC 9110은 3xx 상태 코드와 Location 의미를 정의한다. OAuth 2.0 보안 권고는 redirect URI 검증을 중요하게 다룬다. OWASP는 open redirect를 phishing과 token 탈취 경로로 본다.

일반 REST API에서는 리소스가 새 URI로 이동했을 때 301/308을 사용할 수 있지만, 모바일 앱이 redirect follow를 다르게 처리할 수 있어 버전 이전 공지와 병행한다. 생성 성공은 redirect보다 201 Location이 더 명확한 경우가 많다.

## 예시

```http
HTTP/1.1 303 See Other
Location: /orders/ord_123
```

```java
URI redirect = URI.create(request.getRedirectUrl());
if (!redirect.getHost().equals("app.example.com")) {
    throw new BadRequestException("invalid redirect");
}
```

## 흔한 실수

1. 사용자 입력을 그대로 Location에 넣는다.

```http
GET /login?redirect=https://evil.example/phish
```

open redirect가 된다. 내부 path 또는 allowlist domain만 허용한다.

2. 302가 항상 method를 유지한다고 믿는다.

클라이언트별로 POST가 GET으로 바뀔 수 있다. method 유지가 필요하면 307/308을 사용한다.

3. API client의 redirect 자동 follow를 고려하지 않는다.

Authorization header가 사라지거나 다른 origin으로 이동할 수 있다. API 문서에 redirect 가능성을 명시한다.

4. OAuth redirect URI를 prefix match로 검증한다.

`https://app.example.com.evil.com` 같은 우회가 가능하다. 등록 URI와 정확한 비교를 사용한다.

## 체크 질문

- 303과 307은 method 처리에서 어떻게 다른가?
- Open redirect는 어떤 공격으로 이어질 수 있는가?
- OAuth에서 redirect URI exact match가 중요한 이유는 무엇인가?
- REST 생성 성공에서 201 Location과 redirect는 어떻게 다른 의미를 갖는가?

## 요약

Redirect는 3xx와 Location으로 클라이언트를 다른 URI로 이동시키는 HTTP 기능이다. method 보존 여부, API client 동작, Authorization header 처리, open redirect 방어를 이해해야 안전하게 사용할 수 있다.

## 참고 출처

- https://www.rfc-editor.org/rfc/rfc9110 : 3xx 상태 코드, Location header, method preservation 의미를 반영했다.
- https://datatracker.ietf.org/doc/html/draft-ietf-oauth-security-topics : OAuth redirect URI 검증과 보안 고려사항을 반영했다.
- https://cheatsheetseries.owasp.org/cheatsheets/Unvalidated_Redirects_and_Forwards_Cheat_Sheet.html : open redirect 위험과 방어 방식을 반영했다.

## 자체 검수

이 유닛은 301/302/303/307/308, Location, method preservation, OAuth redirect URI, open redirect처럼 redirect 전용 주제로 작성했다. 예시와 실수도 사용자 입력 Location, 302 method 오해, OAuth prefix match 문제에 집중되어 상태 코드 일반 유닛과 다르다.
