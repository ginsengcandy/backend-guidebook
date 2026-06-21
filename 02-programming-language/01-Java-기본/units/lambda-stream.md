# 람다와 스트림

## 학습 목표

- lambda expression, functional interface, method reference를 설명할 수 있다.
- stream pipeline의 source, intermediate operation, terminal operation, lazy evaluation을 이해한다.
- 백엔드에서 컬렉션 변환, 필터링, 집계에 스트림을 쓰되 성능과 가독성 한계를 판단할 수 있다.

## 핵심 개념

람다는 익명 함수를 간결하게 표현하는 문법이다. Java에서 람다는 하나의 abstract method를 가진 functional interface의 인스턴스로 사용된다. `Predicate<T>`, `Function<T,R>`, `Consumer<T>`, `Supplier<T>` 같은 표준 함수형 인터페이스가 자주 쓰인다.

스트림은 컬렉션이나 배열 같은 source에서 시작해 filter, map, sorted 같은 intermediate operation을 거쳐 collect, count, forEach 같은 terminal operation으로 끝나는 데이터 처리 pipeline이다. Stream은 데이터를 저장하는 컬렉션이 아니라 계산 흐름이다.

Intermediate operation은 lazy하다. terminal operation이 호출되기 전까지 실제 처리가 시작되지 않는다. 이 특성 때문에 pipeline을 조합할 수 있지만, side effect가 있는 람다를 넣으면 실행 시점이 헷갈리기 쉽다.

## 동작 원리

`users.stream().filter(...).map(...).toList()`는 source에서 원소를 하나씩 흘려보내며 조건과 변환을 적용한다. terminal operation이 결과를 요구할 때 pipeline이 실행된다. short-circuit terminal operation인 `findFirst`, `anyMatch`는 필요한 만큼만 처리하고 멈출 수 있다.

람다 안에서는 effectively final인 지역 변수만 캡처할 수 있다. 캡처한 변수를 람다 내부에서 변경할 수 없도록 제한해 실행 흐름을 단순하게 만든다. mutable holder를 우회적으로 사용하면 thread safety와 가독성이 나빠진다.

Parallel stream은 fork-join pool을 사용해 병렬 처리할 수 있지만, 모든 경우에 빠르지 않다. 작업이 작거나 blocking I/O가 있거나 shared mutable state를 건드리면 오히려 느리고 위험하다.

## 백엔드 실무 연결

DTO 변환, 조건 필터링, 단순 집계는 stream과 잘 맞는다. 하지만 복잡한 비즈니스 분기, 예외 처리, 로그가 많이 필요한 흐름은 일반 반복문이 더 읽기 쉬울 수 있다.

JPA entity lazy loading과 stream을 섞을 때는 주의해야 한다. stream pipeline 안에서 `order.getLines().size()` 같은 접근이 DB query를 반복 발생시키면 N+1 문제가 숨어든다.

대량 데이터 처리에서는 stream source가 이미 메모리에 올라온 컬렉션인지 확인한다. DB 전체를 list로 가져온 뒤 stream으로 filter하는 것은 SQL `WHERE`를 애플리케이션으로 밀어낸 것일 수 있다.

## 예시

```java
List<UserSummary> summaries = users.stream()
        .filter(User::active)
        .map(user -> new UserSummary(user.id(), user.name()))
        .toList();
```

활성 사용자 필터링과 DTO 변환처럼 입력 하나가 출력 하나로 바뀌는 흐름은 stream이 간결하다.

## 흔한 실수

- stream에 side effect를 숨긴다.
  ```java
  List<Long> ids = new ArrayList<>();
  users.stream().map(User::id).forEach(ids::add);
  ```
- terminal operation 없이 pipeline만 만든다.
  ```java
  users.stream().filter(User::active); // 실행되지 않음
  ```
- parallel stream으로 blocking I/O를 호출한다.
  ```java
  users.parallelStream().map(api::fetchProfile).toList();
  ```

## 체크 질문

1. Lambda가 functional interface와 연결되는 방식은 무엇인가?
2. Stream intermediate operation이 lazy하다는 말은 무엇인가?
3. `findFirst`와 `anyMatch`는 왜 short-circuit이 가능한가?
4. Parallel stream을 외부 API 호출에 쓰면 어떤 문제가 생길 수 있는가?

## 요약

람다는 함수형 인터페이스 구현을 간결하게 만들고, 스트림은 데이터 처리 pipeline을 선언적으로 표현한다. Stream은 lazy intermediate operation과 terminal operation으로 동작한다. 백엔드에서는 DTO 변환과 집계에 유용하지만, side effect, N+1, blocking I/O, parallel stream 남용을 조심해야 한다.

## 참고 출처

- [Oracle Java Tutorial - Lambda Expressions](https://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html): 람다와 functional interface 관계를 반영했다.
- [Oracle Java 21 Stream](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/Stream.html): stream pipeline, intermediate/terminal operation, laziness를 반영했다.
- [Oracle Java 21 Function](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/function/package-summary.html): 표준 함수형 인터페이스 설명을 반영했다.

## 자체 검수

이 유닛은 lambda expression, functional interface, stream pipeline, intermediate operation, terminal operation, lazy evaluation, parallel stream처럼 람다/스트림 전용 용어로 구성했다. 흔한 실수도 side effect, terminal 누락, parallel blocking I/O처럼 이 주제에 직접 연결된다.
