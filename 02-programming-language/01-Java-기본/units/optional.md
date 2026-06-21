# Optional

## 학습 목표

- `Optional<T>`가 값이 없을 수 있음을 반환 타입으로 표현하는 컨테이너라는 점을 설명할 수 있다.
- `of`, `ofNullable`, `empty`, `map`, `flatMap`, `orElse`, `orElseGet`, `orElseThrow`를 구분할 수 있다.
- 백엔드에서 null 반환, NPE, repository 조회 실패, API 응답 설계를 Optional과 연결할 수 있다.

## 핵심 개념

`Optional<T>`는 값이 있을 수도 없을 수도 있음을 명시적으로 표현하는 객체다. null을 직접 반환하면 호출자는 문서를 보거나 실행 중 NPE를 겪기 전까지 null 가능성을 놓칠 수 있다. Optional은 호출자가 빈 경우를 처리하도록 API 표면에 드러낸다.

`Optional.of(value)`는 value가 null이면 즉시 `NullPointerException`을 던진다. null 가능성이 있으면 `Optional.ofNullable(value)`를 사용한다. 빈 값은 `Optional.empty()`로 표현한다.

`map`은 값이 있을 때 변환하고, 변환 결과를 Optional로 감싼다. 변환 함수가 이미 Optional을 반환하면 `flatMap`을 사용해 중첩 Optional을 피한다. `orElse`는 대체 값을 즉시 평가하고, `orElseGet`은 비어 있을 때만 supplier를 평가한다.

NullAway 논문은 NPE가 현대 Java 프로그램의 주요 crash 원인이라고 설명하고, 빌드 단계 null safety 검사가 실무에서 의미 있음을 보인다. 이 유닛은 그 관점을 "Optional은 null 문제 전체의 해답이 아니라 API 경계에서 null 가능성을 명시하는 도구"라는 설명에 반영했다.

## 동작 원리

Optional은 내부에 값 존재 여부를 가진 wrapper다. `isPresent()`로 확인하고 `get()`으로 꺼낼 수 있지만, 이 방식은 null check를 다른 문법으로 바꾼 것에 가깝다. 보통은 `map`, `filter`, `orElseThrow` 같은 연산으로 빈 경우 처리를 함께 표현한다.

Repository에서 `findById`는 값이 없을 수 있으므로 `Optional<User>`가 자연스럽다. 반대로 DTO field나 entity field에 Optional을 저장하는 것은 권장되지 않는다. Optional은 주로 반환 타입에서 "없을 수 있음"을 알리는 용도다.

`orElse`와 `orElseGet` 차이는 성능과 side effect에 중요하다. 대체 객체 생성이나 DB 조회가 비싸다면 `orElseGet`을 써야 빈 경우에만 실행된다.

## 백엔드 실무 연결

조회 API에서 resource가 없을 때 `null`을 반환하면 controller에서 200/null 응답이 나가거나 뒤에서 NPE가 발생할 수 있다. `Optional`을 `orElseThrow`로 도메인 예외에 연결하면 404 변환이 명확해진다.

Optional은 입력 validation을 대신하지 않는다. request DTO의 nullable field는 Bean Validation이나 명시적 검증으로 처리한다. Optional parameter가 많아지면 API 사용성이 나빠질 수 있다.

캐시 조회에서도 Optional을 조심해야 한다. "캐시에 없음"과 "DB에도 없음"을 구분해야 negative caching이 가능하다. Optional.empty를 캐시에 저장할지 여부는 TTL 정책과 함께 결정한다.

## 예시

```java
UserDto getUser(long id) {
    User user = userRepository.findById(id)
            .orElseThrow(() -> new UserNotFoundException(id));

    return new UserDto(user.id(), user.name());
}
```

값이 없을 수 있는 repository 결과를 도메인 예외로 변환한다. 이후 exception handler가 404 응답을 만든다.

## 흔한 실수

- `Optional.get()`을 바로 호출한다.
  ```java
  User user = repository.findById(id).get(); // 없으면 NoSuchElementException
  ```
- nullable 값을 `Optional.of`에 넣는다.
  ```java
  Optional<String> name = Optional.of(request.name());
  ```
- 비싼 대체 값을 `orElse`에 넣는다.
  ```java
  User user = cache.find(id).orElse(loadFromDatabase(id)); // 항상 DB 호출
  ```

## 체크 질문

1. `Optional.of`와 `Optional.ofNullable`은 null 입력에서 어떻게 다른가?
2. `orElse`와 `orElseGet`의 평가 시점 차이는 무엇인가?
3. Optional을 반환 타입에 쓰는 것과 field에 저장하는 것은 왜 다르게 봐야 하는가?
4. Optional이 NPE를 줄일 수 있지만 null safety 전체 해답은 아닌 이유는 무엇인가?

## 요약

Optional은 값이 없을 수 있음을 API 반환 타입으로 드러내는 컨테이너다. `map`, `flatMap`, `orElseThrow`, `orElseGet`을 사용하면 빈 경우 처리를 명확히 표현할 수 있다. 백엔드에서는 repository 조회 실패, 404 변환, cache miss 표현에 유용하지만 DTO/entity field 남용과 `get()` 직접 호출은 피해야 한다.

## 참고 출처

- [Oracle Java 21 Optional](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Optional.html): Optional API와 intended use를 반영했다.
- [NullAway: Practical Type-Based Null Safety for Java](https://arxiv.org/abs/1907.02127): NPE가 실무 Java crash의 주요 원인이라는 연구 배경을 null 처리 실무 연결에 반영했다.
- [Oracle Java 21 NoSuchElementException](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/NoSuchElementException.html): 빈 Optional에서 `get()` 호출 위험을 설명하는 데 반영했다.

## 자체 검수

이 유닛은 Optional, empty, ofNullable, map, flatMap, orElse, orElseGet, orElseThrow, NPE처럼 Optional 전용 사용법과 null 처리에 집중했다. 흔한 실수도 `get()`, `of(null)`, `orElse` eager evaluation이라 다른 Java API 유닛에 그대로 붙이기 어렵다.
