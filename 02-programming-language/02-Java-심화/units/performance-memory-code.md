# 성능과 메모리 관점의 코드 작성

## 학습 목표

- allocation rate, object lifetime, boxing, string concatenation, collection capacity가 성능에 미치는 영향을 설명할 수 있다.
- CPU 최적화보다 측정, 프로파일링, 알고리즘 개선이 먼저라는 원칙을 이해한다.
- 백엔드 코드에서 불필요한 객체 생성, N+1, 대용량 로딩, 로그 비용을 줄일 수 있다.

## 핵심 개념

성능 좋은 Java 코드는 "짧아 보이는 코드"가 아니라 요구 처리량과 지연 시간에서 예측 가능하게 동작하는 코드다. JVM JIT와 GC가 많은 최적화를 해주지만, 알고리즘 복잡도, allocation rate, I/O round trip, lock contention은 개발자가 설계해야 한다.

Allocation rate는 단위 시간당 새로 만드는 객체 양이다. 객체가 금방 죽어도 young GC 부담을 만든다. request마다 대형 list, string, temporary DTO를 과도하게 만들면 CPU는 비즈니스 로직보다 할당과 GC에 쓰인다.

Boxing은 primitive를 wrapper 객체로 감싸는 것이다. `int`가 `Integer`로 바뀌면 객체 할당과 null 가능성이 생긴다. Stream에서 `map`과 `mapToInt` 선택도 boxing 비용에 영향을 줄 수 있다.

컬렉션 capacity는 resize 비용과 메모리 사용량을 좌우한다. 예상 크기를 알면 `new ArrayList<>(size)`가 resize를 줄인다. 반대로 너무 큰 초기 capacity는 빈 공간으로 메모리를 낭비한다.

## 동작 원리

String은 immutable이다. 루프에서 `result += part`를 반복하면 매번 새 String을 만들 수 있다. 컴파일러가 단순한 경우 최적화해도, 반복 누적은 `StringBuilder`를 쓰는 편이 명확하다.

Logging도 비용이 있다. 비활성 log level이라도 문자열 결합이 먼저 실행되면 비용을 이미 지불한다. parameterized logging이나 lazy supplier를 사용해 필요할 때만 메시지를 만든다.

대용량 데이터는 한 번에 메모리에 올리지 않는다. DB cursor, pagination, streaming parser, chunk processing을 사용하면 peak memory를 낮출 수 있다. 하지만 stream 처리도 downstream이 느리면 backpressure가 필요하다.

성능 최적화는 측정으로 시작한다. JFR, async-profiler, GC log, allocation profiling, DB slow query, APM trace를 통해 CPU, allocation, lock, I/O 중 무엇이 병목인지 본다. 추측 기반 micro-optimization은 유지보수성만 해칠 수 있다.

## 백엔드 실무 연결

API 응답 조립에서 모든 entity를 가져온 뒤 Java에서 필터링하면 DB 인덱스를 버리는 셈이다. `WHERE`, `LIMIT`, projection을 DB에 위임하고, 애플리케이션에서는 필요한 데이터만 조립한다.

대량 엑셀/CSV 다운로드는 전체 rows를 list에 담아 문자열로 합치면 heap이 급증한다. writer에 chunk 단위로 쓰고 flush하는 구조가 안전하다.

로그는 장애 분석에 필요하지만 request body 전체, 대형 DTO, stack trace 중복을 매 요청 남기면 I/O와 storage 비용이 커진다. sampling, level, redaction, structured logging을 함께 설계한다.

## 예시

```java
String csv(List<User> users) {
    StringBuilder builder = new StringBuilder(users.size() * 32);
    for (User user : users) {
        builder.append(user.id())
                .append(',')
                .append(user.name())
                .append('\n');
    }
    return builder.toString();
}
```

반복 문자열 누적에 `StringBuilder`를 사용하고 대략적인 초기 크기를 잡아 내부 배열 resize를 줄인다.

## 흔한 실수

- 루프에서 문자열을 계속 `+`로 누적한다.
  ```java
  for (User user : users) csv += user.name() + "\n";
  ```
- 로그 level이 꺼져도 비싼 문자열을 먼저 만든다.
  ```java
  log.debug("payload=" + objectMapper.writeValueAsString(dto));
  ```
- DB에서 필터링할 수 있는 데이터를 전부 가져온다.
  ```java
  users.stream().filter(User::active).toList(); // DB WHERE active=true 가능 여부 확인
  ```

## 체크 질문

1. Allocation rate가 높으면 GC와 CPU에 어떤 영향을 주는가?
2. Boxing은 성능과 null 안정성 관점에서 어떤 비용을 만드는가?
3. 대용량 데이터를 한 번에 list로 올리는 방식이 위험한 이유는 무엇인가?
4. 성능 최적화 전에 어떤 지표와 프로파일을 먼저 봐야 하는가?

## 요약

성능과 메모리 관점의 Java 코드는 알고리즘, I/O round trip, allocation rate, GC, boxing, collection capacity, logging 비용을 함께 고려한다. 최적화는 추측이 아니라 측정에서 시작해야 한다. 백엔드에서는 DB에 맡길 일과 JVM에서 처리할 일을 나누고, 대용량 데이터는 chunk/streaming으로 다뤄 peak memory를 낮춘다.

## 참고 출처

- [Oracle Java 21 Java Flight Recorder Runtime Guide](https://docs.oracle.com/en/java/javase/21/jfapi/index.html): JFR 기반 런타임 관찰과 프로파일링 관점을 반영했다.
- [Oracle HotSpot VM Garbage Collection Tuning Guide](https://docs.oracle.com/en/java/javase/21/gctuning/index.html): allocation, heap, GC 관찰을 성능 설명에 반영했다.
- [Oracle Java 21 StringBuilder](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/StringBuilder.html): mutable character sequence로 문자열 누적 비용을 줄이는 예시에 반영했다.

## 자체 검수

이 유닛은 allocation rate, boxing, StringBuilder, collection capacity, GC log, profiling, JFR, peak memory처럼 성능/메모리 코드 작성 전용 개념으로 구성했다. 흔한 실수도 문자열 누적, 비싼 로그, DB 필터링 누락처럼 실제 코드 성능 문제에 직접 연결된다.
