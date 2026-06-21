# XSS

## 학습 목표

XSS(Cross-Site Scripting)가 신뢰하지 않은 입력이 브라우저에서 스크립트로 실행되는 취약점임을 이해한다. Stored/Reflected/DOM XSS, output encoding, sanitization, CSP, HttpOnly cookie를 백엔드와 프론트 협업 관점에서 설명할 수 있어야 한다.

## 핵심 개념

XSS는 공격자가 삽입한 JavaScript가 다른 사용자의 브라우저에서 실행되는 취약점이다. 게시글, 댓글, 프로필 이름, 검색어처럼 사용자가 입력한 값이 HTML에 그대로 반영될 때 발생한다.

Stored XSS는 악성 입력이 DB에 저장된 뒤 여러 사용자에게 실행되는 형태다. Reflected XSS는 URL query나 form 입력이 응답에 즉시 반사될 때 발생한다. DOM XSS는 서버 응답보다 브라우저 JavaScript가 DOM에 위험하게 삽입할 때 발생한다.

Output encoding은 XSS 방어의 기본이다. HTML context, attribute context, JavaScript string context, URL context마다 인코딩 방식이 다르다. `<`를 `&lt;`로 바꾸는 HTML escaping이 JavaScript context까지 해결하지는 않는다.

Sanitization은 제한된 HTML을 허용할 때 필요하다. 예를 들어 게시글 본문에 `<b>`는 허용하고 `<script>`와 `onerror`는 제거한다. 직접 정규식으로 HTML을 파싱하기보다 검증된 sanitizer를 사용한다.

## 동작 원리

취약한 서버나 프론트가 사용자 입력을 HTML로 해석되게 넣으면 브라우저는 이를 코드로 실행한다. 공격자는 세션 쿠키 탈취, CSRF token 탈취, 가짜 폼 표시, API 호출을 시도할 수 있다. HttpOnly cookie는 쿠키 읽기를 줄이지만, XSS 자체를 막지는 못한다.

CSP(Content Security Policy)는 script 실행 출처를 제한해 피해를 줄인다. `script-src 'self'` 같은 정책은 inline script 실행을 막을 수 있다. 다만 CSP는 보조 방어이며, 출력 인코딩과 sanitizer가 우선이다.

백엔드는 API 응답에 HTML이 아닌 JSON을 보내더라도 안전하다고만 볼 수 없다. 프론트가 JSON 값을 `innerHTML`에 넣으면 DOM XSS가 발생한다. 따라서 API 필드의 의미와 렌더링 context를 프론트와 공유해야 한다.

## 백엔드 실무 연결

상품 리뷰에 `<img src=x onerror=fetch('/me')>`가 저장되면 관리자 리뷰 관리 화면에서 실행될 수 있다. 백엔드는 리뷰 본문을 plain text로 취급하고, 프론트는 textContent로 렌더링한다. rich text가 필요하면 허용 태그 목록 sanitizer를 서버 또는 프론트 한쪽에서 일관되게 적용한다.

OWASP XSS Prevention Cheat Sheet는 context별 output encoding과 HTML sanitizer 사용을 강조한다. MDN은 CSP가 inline script와 외부 script 출처를 제한할 수 있음을 설명한다. 이 내용을 반영해 관리자 화면에도 사용자 생성 콘텐츠 방어를 적용한다.

## 예시

취약한 렌더링:

```javascript
commentBox.innerHTML = response.comment;
```

안전한 plain text 렌더링:

```javascript
commentBox.textContent = response.comment;
```

서버 응답 헤더 예시:

```http
Content-Security-Policy: default-src 'self'; script-src 'self'
```

## 흔한 실수

1. 입력 저장 시 한 번만 필터링하면 충분하다고 믿는다.

입력은 여러 context에서 사용될 수 있다. 출력 context에 맞춰 인코딩한다.

2. HTML sanitizer를 정규식으로 직접 만든다.

```java
html.replaceAll("<script.*?>.*?</script>", "")
```

우회가 쉽다. 검증된 sanitizer를 사용한다.

3. 관리자 화면은 안전하다고 가정한다.

관리자 화면은 사용자 입력을 많이 보므로 stored XSS 피해가 크다. 같은 방어를 적용한다.

4. HttpOnly cookie만으로 XSS를 해결했다고 본다.

쿠키 읽기는 막아도 공격자가 브라우저에서 API를 호출할 수 있다. XSS 실행 자체를 막아야 한다.

## 체크 질문

- Stored XSS와 Reflected XSS는 입력이 저장되는지 여부에서 어떻게 다른가?
- Output encoding이 context별로 달라야 하는 이유는 무엇인가?
- `innerHTML`과 `textContent`는 XSS 관점에서 어떻게 다른가?
- CSP는 XSS 방어에서 어떤 위치의 보조 방어인가?

## 요약

XSS는 사용자 입력이 브라우저에서 코드로 실행되는 취약점이다. 방어의 핵심은 context별 output encoding, 안전한 DOM API, 검증된 sanitizer, CSP, HttpOnly cookie를 조합하는 것이다.

## 참고 출처

- https://owasp.org/www-community/attacks/xss/ : XSS 유형과 공격 개념을 반영했다.
- https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html : context별 output encoding과 sanitizer 방어를 반영했다.
- https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP : CSP header와 script 실행 제한 방식을 반영했다.

## 자체 검수

이 유닛은 Stored/Reflected/DOM XSS, output encoding, sanitizer, CSP, `innerHTML`처럼 XSS 전용 개념으로 작성했다. 예시와 실수도 댓글 렌더링, 관리자 화면 stored XSS, HttpOnly 한계에 집중되어 다른 웹 보안 유닛과 다르다.
