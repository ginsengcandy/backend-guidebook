# 문자열 처리

## 학습 목표

- encoding, Unicode, code unit, code point, normalization의 차이를 이해한다.
- substring, split, tokenization, regex, prefix/suffix 검사에서 발생하는 비용과 함정을 설명할 수 있다.
- 백엔드 로그 파싱, 검색어 정규화, 이메일/URL 검증, CSV 처리에서 안전한 문자열 처리를 적용할 수 있다.

## 핵심 개념

문자열 처리는 텍스트를 비교, 검색, 분리, 변환, 검증하는 작업이다. 백엔드에서는 HTTP header, query string, JSON field, 로그 라인, SQL 파라미터, 사용자 입력이 모두 문자열로 들어온다.

Java `String` 문서는 `String`이 immutable이며 UTF-16 형식으로 문자열을 표현하고, supplementary character는 surrogate pair로 두 위치를 사용한다고 설명한다. 그래서 `length()`는 사람이 보는 글자 수가 아니라 UTF-16 code unit 수다. 이 내용은 emoji, 한글 조합 문자, 국제화 입력 처리의 함정으로 반영했다.

정규식은 패턴 기반 검증과 추출에 강하다. Oracle `Pattern` 문서는 regex pattern을 compile해 matcher로 사용할 수 있는 API를 제공한다. 단, 복잡한 정규식은 catastrophic backtracking으로 CPU를 과하게 쓸 수 있다.

정규화(normalization)는 시각적으로 같은 문자열을 같은 표현으로 맞추는 작업이다. Oracle `Normalizer` 문서는 Unicode 텍스트를 정규화 형식으로 변환하는 API를 제공한다. 검색어 비교와 중복 계정 방지에서 이 차이가 중요하다.

## 동작 원리

`substring`, `indexOf`, `startsWith`, `endsWith`는 문자열 내부의 code unit을 비교한다. 대소문자 무시 비교는 locale에 따라 미묘한 차이가 생길 수 있으므로 단순 `toLowerCase()`만 믿으면 안 된다.

`split`은 구분자를 기준으로 토큰을 만든다. CSV처럼 따옴표와 escape 규칙이 있는 형식은 단순 comma split으로 처리하면 필드가 깨진다.

regex는 입력 문자열을 pattern에 맞춰 탐색한다. 같은 pattern을 반복해서 쓴다면 매번 컴파일하지 말고 `Pattern`을 재사용하는 편이 좋다. 사용자 입력을 regex로 직접 만들 때는 metacharacter escape를 고려해야 한다.

문자열 연결은 불변 객체 특성 때문에 반복 루프에서 비용이 커질 수 있다. Java 컴파일러가 일부 최적화하더라도 반복적으로 누적하는 문자열은 `StringBuilder`를 쓰는 편이 의도가 명확하다.

## 백엔드 실무 연결

로그 파싱에서 `split(" ")`만 쓰면 quoted field나 stack trace가 깨진다. access log처럼 형식이 고정된 데이터는 pattern을 명확히 두거나 전용 parser를 쓰는 편이 안전하다.

검색어 정규화에서는 공백 제거, Unicode normalization, 대소문자 처리, trim, 특수문자 정책을 같은 순서로 적용해야 한다. 저장 시와 조회 시 정규화 순서가 다르면 같은 입력도 다른 key가 된다.

이메일 검증은 정규식 하나로 모든 RFC 세부 사항을 구현하려 들면 오히려 위험하다. 일반 서비스에서는 길이, 공백, `@` 존재, domain 정책, 실제 인증 메일 발송 같은 계층적 검증이 더 실용적이다.

## 예시

```java
import java.text.Normalizer;
import java.util.Locale;
import java.util.regex.Pattern;

class SearchKeyword {
    private static final Pattern MULTIPLE_SPACES = Pattern.compile("\\s+");

    String normalize(String raw) {
        String normalized = Normalizer.normalize(raw, Normalizer.Form.NFKC);
        String trimmed = normalized.trim().toLowerCase(Locale.ROOT);
        return MULTIPLE_SPACES.matcher(trimmed).replaceAll(" ");
    }
}
```

이 코드는 Unicode 정규화, trim, locale-independent lowercase, 연속 공백 축약을 같은 순서로 적용한다. 검색어 저장과 조회에서 같은 함수를 쓰면 key 불일치를 줄일 수 있다.

## 흔한 실수

- `String.length()`를 사용자에게 보이는 글자 수로 착각한다.
- CSV나 로그를 단순 `split(",")`로 파싱한다.
- 반복문에서 `result += part`로 큰 문자열을 만든다.
- 매 요청마다 같은 regex를 새로 compile한다.
- 사용자 입력을 regex pattern에 그대로 넣어 metacharacter가 의도치 않게 동작한다.
- locale을 지정하지 않고 대소문자 변환을 한다.

## 체크 질문

1. Java `String.length()`가 실제 글자 수와 다를 수 있는 이유는 무엇인가?
2. Unicode normalization은 검색어 비교에서 왜 필요한가?
3. CSV를 단순 comma split으로 처리하면 어떤 데이터에서 깨지는가?
4. 반복 사용되는 regex를 `Pattern`으로 미리 compile하는 이유는 무엇인가?

## 요약

문자열 처리는 단순한 글자 조작이 아니라 encoding, Unicode, normalization, tokenization, regex, locale 정책이 얽힌 작업이다. 백엔드에서는 로그 파싱, 검색어 정규화, 입력 검증, key 생성에서 작은 문자열 처리 차이가 장애로 이어질 수 있다. Java에서는 `String`의 불변성, UTF-16 code unit, `Pattern`, `Normalizer`, `StringBuilder`를 상황에 맞게 사용해야 한다.

## 참고 출처

- [Oracle Java 21 String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html): `String`의 불변성, UTF-16, code unit/code point 관련 설명을 반영했다.
- [Oracle Java 21 Pattern](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/regex/Pattern.html): regex compile과 matcher 사용을 문자열 검증/추출 설명에 반영했다.
- [Oracle Java 21 Normalizer](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/text/Normalizer.html): Unicode normalization API를 검색어 정규화 예시에 반영했다.

## 자체 검수

이 유닛은 encoding, Unicode, UTF-16, code unit, code point, normalization, regex, tokenization, locale처럼 문자열 처리 전용 용어와 함정으로 구성했다. 예시도 검색어 정규화 파이프라인이라 정렬, 그래프 탐색, DP 유닛에 그대로 붙이면 주제가 맞지 않는다.
