# 날짜/시간 API

## 학습 목표

- `Instant`, `LocalDate`, `LocalDateTime`, `ZonedDateTime`, `OffsetDateTime`, `Duration`, `Period`를 구분할 수 있다.
- timezone, offset, clock, daylight saving time이 서버 시간 처리에 미치는 영향을 이해한다.
- 백엔드에서 DB 저장, API 응답, 만료 시간, 스케줄링을 `java.time`으로 안전하게 다룰 수 있다.

## 핵심 개념

Java의 `java.time` 패키지는 날짜와 시간을 불변 객체로 다루는 현대 API다. 예전 `Date`, `Calendar`보다 타입이 명확하고 thread-safe하게 설계되었다.

`Instant`는 UTC timeline의 한 순간이다. 로그 timestamp, 이벤트 발생 시각, 만료 시각 저장에 적합하다. `LocalDate`는 시간대 없는 날짜, `LocalDateTime`은 시간대 없는 날짜와 시간이다. `LocalDateTime`은 "어느 지역의 시간인가"가 없으므로 전 세계 서비스의 절대 시각 저장에는 위험하다.

`ZonedDateTime`은 timezone region 정보까지 가진다. `Asia/Seoul`, `America/New_York`처럼 DST 규칙이 있는 지역에 유용하다. `OffsetDateTime`은 `+09:00` 같은 fixed offset을 가진다. offset은 특정 순간의 UTC 차이이고, timezone은 역사적/미래 DST 규칙을 포함하는 지역 ID다.

`Duration`은 초/나노초 기반 시간량이고, `Period`는 년/월/일 기반 날짜량이다. "30일"과 "1개월"은 달 길이 때문에 항상 같지 않다.

## 동작 원리

`Instant.now()`는 현재 UTC 순간을 만든다. 테스트 가능성을 위해 서비스 코드에서 직접 호출하기보다 `Clock`을 주입하면 시간을 고정한 테스트가 가능하다.

사용자 입력이 `2026-06-16 10:00`처럼 timezone 없는 값이면 이것은 아직 절대 시각이 아니다. 사용자의 timezone과 결합해 `ZonedDateTime`을 만들고, 저장 시 `Instant`로 변환하는 흐름이 안전하다.

DST가 있는 지역에서는 하루가 항상 24시간이 아니다. `ZonedDateTime.plusDays(1)`과 `plus(Duration.ofHours(24))`는 DST 전환일에 다른 결과가 될 수 있다. 예약 발송, 정기 결제, 매일 자정 배치에서는 날짜 기반인지 정확한 시간량 기반인지 구분해야 한다.

## 백엔드 실무 연결

DB에는 보통 절대 시각을 UTC `Instant`로 저장하고, 사용자에게 보여줄 때 timezone으로 변환한다. API 응답은 ISO-8601 형식을 사용하고 offset을 포함하면 클라이언트 해석이 안정된다.

만료 시간은 `Instant expiresAt`으로 저장하는 편이 명확하다. "로그인 후 30분"은 `Duration.ofMinutes(30)`을 현재 `Instant`에 더한다. "다음 달 1일" 같은 규칙은 `LocalDate`/`Period`와 timezone을 함께 다룬다.

서버 기본 timezone에 의존하면 환경마다 결과가 달라진다. 로컬 개발 PC, CI, 운영 컨테이너의 timezone이 다르면 `LocalDateTime.now()` 기반 코드가 다르게 동작한다.

## 예시

```java
import java.time.Clock;
import java.time.Duration;
import java.time.Instant;

class TokenService {
    private final Clock clock;

    TokenService(Clock clock) {
        this.clock = clock;
    }

    Instant expiresAt() {
        return Instant.now(clock).plus(Duration.ofMinutes(30));
    }
}
```

`Clock`을 주입하면 테스트에서 `Clock.fixed(...)`로 현재 시각을 고정할 수 있다. 만료 시각은 UTC timeline의 한 순간인 `Instant`로 표현한다.

## 흔한 실수

- 절대 시각 저장에 `LocalDateTime`을 쓴다.
  ```java
  LocalDateTime createdAt = LocalDateTime.now(); // timezone 정보 없음
  ```
- 서버 기본 timezone에 의존한다.
  ```java
  LocalDate today = LocalDate.now(); // 운영 환경 timezone에 따라 달라짐
  ```
- 날짜량과 시간량을 혼동한다.
  ```java
  zoned.plus(Duration.ofHours(24)); // "내일 같은 현지 시각"과 다를 수 있음
  ```

## 체크 질문

1. `Instant`와 `LocalDateTime`은 어떤 점에서 다르고, 저장 시각에는 무엇이 더 적합한가?
2. Timezone과 offset은 왜 같은 개념이 아닌가?
3. `Duration`과 `Period`는 각각 어떤 종류의 시간을 표현하는가?
4. `Clock`을 주입하면 시간 관련 테스트가 어떻게 쉬워지는가?

## 요약

`java.time`은 날짜와 시간을 명확한 타입으로 나누어 다룬다. 절대 시각은 `Instant`, 지역 날짜는 `LocalDate`, timezone 포함 시간은 `ZonedDateTime`, offset 포함 시간은 `OffsetDateTime`이 적합하다. 백엔드에서는 UTC 저장, 사용자 timezone 변환, DST, 만료 시간, 테스트용 `Clock`을 함께 설계해야 한다.

## 참고 출처

- [Oracle Java 21 java.time package](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/time/package-summary.html): `java.time` 패키지의 날짜/시간 타입 전체 구조를 반영했다.
- [Oracle Java 21 Instant](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/time/Instant.html): UTC timeline의 순간 표현을 저장 시각 설명에 반영했다.
- [Oracle Java 21 ZonedDateTime](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/time/ZonedDateTime.html): timezone, DST, region-based time handling 설명을 반영했다.

## 자체 검수

이 유닛은 Instant, LocalDateTime, ZonedDateTime, OffsetDateTime, timezone, offset, Duration, Period, Clock, DST처럼 날짜/시간 API 전용 용어로 구성했다. 흔한 실수도 절대 시각 저장, 서버 기본 timezone, 날짜량/시간량 혼동이라 Optional이나 컬렉션 유닛과 겹치지 않는다.
