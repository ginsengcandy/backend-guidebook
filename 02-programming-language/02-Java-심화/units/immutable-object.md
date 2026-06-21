# 불변 객체

## 학습 목표

- 불변 객체가 생성 후 관찰 가능한 상태를 바꾸지 않는 객체라는 점을 설명할 수 있다.
- final field, defensive copy, unmodifiable collection, shallow/deep immutability를 구분할 수 있다.
- 백엔드에서 value object, DTO, cache value, thread-safe 설계에 불변성을 적용할 수 있다.

## 핵심 개념

불변 객체는 생성된 뒤 외부에서 관찰 가능한 상태가 변하지 않는 객체다. Java의 `String`, `Integer`, `LocalDateTime` 같은 많은 표준 타입은 불변이다. 불변 객체는 공유해도 상태가 바뀌지 않으므로 동시성에서 안전해지기 쉽다.

`final` field는 한 번 초기화된 뒤 다른 값을 대입할 수 없다. 하지만 final은 참조 자체만 고정한다. `final List<String> names`는 다른 리스트로 바꿀 수 없지만, 그 리스트가 mutable이면 내부 원소는 바뀔 수 있다.

Defensive copy는 외부 mutable 객체를 내부에 저장하거나 외부로 반환할 때 복사해 캡슐화를 지키는 방법이다. `List.copyOf`는 구조 변경 불가능한 리스트를 만들지만, 원소 객체가 mutable이면 deep immutability는 아니다.

## 동작 원리

불변 객체는 모든 필드를 private final로 두고, 생성자에서 유효성을 검증하며, setter를 제공하지 않는다. mutable 입력은 복사하고, mutable 내부 상태를 반환할 때도 복사하거나 unmodifiable view를 제공한다.

불변 객체의 상태 변경은 기존 객체를 바꾸는 대신 새 객체를 반환하는 방식으로 표현한다. `money.add(other)`가 내부 amount를 바꾸지 않고 새 Money를 반환하면, 기존 Money를 참조하는 다른 코드에 영향이 없다.

Java Memory Model에서 final field는 안전한 초기화와 관련된 특별한 보장을 가진다. 올바르게 생성된 불변 객체를 다른 스레드에 공유하면 synchronization 부담이 줄어든다.

## 백엔드 실무 연결

금액, 이메일, 기간, 좌표, 정책 key 같은 value object는 불변으로 만드는 편이 좋다. 한번 검증된 값이 중간에 바뀌지 않아 도메인 규칙을 안정적으로 유지한다.

Cache value가 mutable이면 한 요청이 캐시에서 꺼낸 객체를 수정해 다른 요청에 영향을 줄 수 있다. 캐시에 넣는 값은 불변 DTO로 만들거나 꺼낼 때 복사한다.

API response DTO를 불변으로 만들면 serialization 전후에 다른 코드가 내용을 바꾸는 위험이 줄어든다. Record는 간단한 immutable data carrier로 유용하지만, component가 mutable이면 얕은 불변만 제공한다.

## 예시

```java
import java.util.List;

public final class Team {
    private final String name;
    private final List<String> members;

    public Team(String name, List<String> members) {
        this.name = name;
        this.members = List.copyOf(members);
    }

    public List<String> members() {
        return members;
    }
}
```

`List.copyOf`로 외부 리스트 변경을 차단하고, 반환 리스트도 구조 변경이 불가능하다.

## 흔한 실수

- final collection이면 내부도 불변이라고 생각한다.
  ```java
  private final List<String> names = new ArrayList<>();
  names.add("kim");
  ```
- 생성자에서 mutable 입력을 그대로 저장한다.
  ```java
  this.members = members; // 외부에서 members를 계속 수정 가능
  ```
- 불변 객체 method가 자기 상태를 바꾼다.
  ```java
  Money add(Money other) { this.amount = amount.add(other.amount); return this; }
  ```

## 체크 질문

1. final field와 불변 객체는 왜 같은 뜻이 아닌가?
2. Defensive copy가 필요한 입력/출력 상황은 무엇인가?
3. Shallow immutability와 deep immutability는 어떻게 다른가?
4. Cache value를 불변으로 만들면 어떤 동시성 문제를 줄일 수 있는가?

## 요약

불변 객체는 생성 후 상태가 변하지 않는 객체다. final field, 생성자 검증, defensive copy, setter 제거, 새 객체 반환 방식으로 만든다. 백엔드에서는 value object, cache value, response DTO, 동시성 공유 데이터에 불변성을 적용하면 버그 표면이 줄어든다.

## 참고 출처

- [Oracle Java Tutorial - Immutable Objects](https://docs.oracle.com/javase/tutorial/essential/concurrency/immutable.html): 불변 객체가 동시성에서 안전해지는 이유를 반영했다.
- [Oracle Java 21 String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html): Java 표준 불변 객체의 대표 예시로 반영했다.
- [Oracle Java 21 List](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/List.html): unmodifiable list factory와 mutability 제약 설명을 반영했다.

## 자체 검수

이 유닛은 immutable object, final field, defensive copy, shallow/deep immutability, unmodifiable collection, value object처럼 불변성 전용 개념으로 구성했다. 흔한 실수도 final collection과 mutable 입력 저장 문제라 일반 클래스 설계 문서와 구별된다.
