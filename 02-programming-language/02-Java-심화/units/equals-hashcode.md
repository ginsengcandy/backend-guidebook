# equals/hashCode

## 학습 목표

- `equals`와 `hashCode`의 계약을 설명할 수 있다.
- reflexive, symmetric, transitive, consistent, null comparison 규칙을 이해한다.
- 백엔드에서 entity, value object, HashMap key, Set 중복 제거에 올바르게 적용할 수 있다.

## 핵심 개념

`equals`는 두 객체가 논리적으로 같은지 판단하는 method다. `hashCode`는 hash 기반 자료구조가 bucket을 찾기 위해 사용하는 정수 값이다. 둘은 반드시 함께 생각해야 한다.

Java `Object.equals` 계약은 reflexive, symmetric, transitive, consistent, non-null comparison을 요구한다. `hashCode` 계약은 equals가 true인 두 객체가 같은 hashCode를 반환해야 한다고 요구한다. 반대로 hashCode가 같다고 equals가 true일 필요는 없다.

`HashMap`과 `HashSet`은 먼저 hashCode로 bucket을 찾고, bucket 안에서 equals로 정확한 객체를 비교한다. equals만 재정의하고 hashCode를 재정의하지 않으면 논리적으로 같은 객체를 다른 bucket에서 찾게 되어 조회 실패가 발생할 수 있다.

## 동작 원리

Value object는 보통 모든 의미 있는 필드를 equals/hashCode에 포함한다. `Email("a@x.com")` 두 개는 다른 인스턴스여도 같은 값이면 같다고 보는 것이 자연스럽다.

Entity는 식별자와 생명주기가 있으므로 더 조심해야 한다. JPA entity의 id가 DB 저장 후 생긴다면, 저장 전 hashCode와 저장 후 hashCode가 달라질 수 있다. mutable field를 hashCode에 넣고 객체를 HashSet에 넣은 뒤 field를 바꾸면 set에서 찾을 수 없다.

상속이 있는 equals는 symmetry를 깨기 쉽다. `instanceof`를 쓸지 `getClass()`를 쓸지 정책이 필요하다. 값 타입은 final class나 record로 만드는 편이 단순하다.

## 백엔드 실무 연결

DTO 중복 제거, Map key, idempotency key, cache key는 equals/hashCode 품질에 직접 의존한다. key 객체가 `tenantId`를 빼먹으면 멀티테넌트 환경에서 다른 고객 데이터를 같은 key로 볼 수 있다.

JPA entity를 HashSet에 넣을 때는 lifecycle을 고려한다. id가 아직 null인 transient entity와 persistence context 안의 proxy 객체가 equals에서 문제를 만들 수 있다.

Record는 component 기반 equals/hashCode를 자동 생성하므로 value object나 response DTO에 유용하다. 하지만 mutable component를 담으면 얕은 equality라는 점은 그대로 남는다.

## 예시

```java
record CacheKey(long tenantId, long userId) {}

Map<CacheKey, UserProfile> cache = new HashMap<>();
cache.put(new CacheKey(1L, 10L), profile);
UserProfile found = cache.get(new CacheKey(1L, 10L));
```

record는 `tenantId`와 `userId`를 모두 포함한 equals/hashCode를 제공하므로 cache key로 쓰기 쉽다.

## 흔한 실수

- equals만 재정의하고 hashCode를 빼먹는다.
  ```java
  @Override public boolean equals(Object o) { return id == ((User)o).id; }
  ```
- mutable field를 hash key에 사용한다.
  ```java
  set.add(user);
  user.setEmail("new@example.com"); // hashCode가 바뀌면 조회 실패 가능
  ```
- 멀티테넌트 key에서 tenant를 누락한다.
  ```java
  record UserKey(long userId) {} // tenantId 누락
  ```

## 체크 질문

1. equals가 true인 두 객체의 hashCode는 어떤 관계여야 하는가?
2. HashMap은 hashCode와 equals를 어떤 순서로 사용하는가?
3. Mutable field를 hashCode에 넣으면 왜 위험한가?
4. JPA entity equals/hashCode가 value object보다 어려운 이유는 무엇인가?

## 요약

equals/hashCode는 객체의 논리적 동등성과 hash 기반 자료구조 동작을 결정한다. 계약을 어기면 Set 중복 제거, Map 조회, cache key, idempotency key가 조용히 깨진다. Value object는 record/final class로 단순화하고, entity는 lifecycle과 proxy를 고려해야 한다.

## 참고 출처

- [Oracle Java 21 Object](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Object.html): equals/hashCode 계약을 반영했다.
- [Oracle Java 21 HashMap](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/HashMap.html): hash 기반 조회와 key 비교 동작을 반영했다.
- [Oracle Java 21 Record](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Record.html): record의 component 기반 equals/hashCode 생성을 반영했다.

## 자체 검수

이 유닛은 equals contract, hashCode contract, HashMap bucket, value object, entity lifecycle, mutable key처럼 equals/hashCode 전용 문제로 구성했다. 흔한 실수도 equals/hashCode 누락과 tenant key 누락이라 다른 Java 심화 유닛과 명확히 구별된다.
