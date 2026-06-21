# 컬렉션 프레임워크

## 학습 목표

- `List`, `Set`, `Map`, `Queue`, `Deque`의 목적과 대표 구현체를 비교할 수 있다.
- `ArrayList`, `HashSet`, `HashMap`, `TreeMap`, `ArrayDeque`의 성능 특성을 설명할 수 있다.
- 백엔드에서 중복 제거, 조회 인덱스, 순서 보존, 불변 컬렉션을 적절히 선택할 수 있다.

## 핵심 개념

Java Collections Framework는 여러 객체를 다루는 표준 인터페이스와 구현체 묶음이다. `List`는 순서와 중복을 허용하고, `Set`은 중복을 허용하지 않으며, `Map`은 key-value mapping을 제공한다. `Queue`와 `Deque`는 작업 대기열과 양끝 삽입/삭제에 적합하다.

구현체마다 비용이 다르다. `ArrayList`는 인덱스 접근과 끝 추가에 강하고, `LinkedList`는 노드 기반이지만 인덱스 접근이 느리다. `HashMap`과 `HashSet`은 hashCode/equals 기반 평균 O(1) 조회를 제공하고, `TreeMap`과 `TreeSet`은 정렬된 key 순서를 유지하며 log(n) 비용을 가진다.

컬렉션은 mutability도 중요하다. `List.of`나 `List.copyOf`로 만든 컬렉션은 구조 변경이 불가능하다. 불변 컬렉션은 API 응답 조립이나 객체 내부 상태 보호에 유용하지만, 얕은 불변이므로 안의 객체가 mutable이면 그 객체 상태는 바뀔 수 있다.

## 동작 원리

`HashMap`은 key의 hashCode로 bucket을 찾고 equals로 정확한 key를 비교한다. key 객체의 equals/hashCode 계약이 깨지면 조회 실패나 중복 저장이 발생한다.

`ArrayList`는 내부 배열을 사용한다. capacity가 부족하면 더 큰 배열로 복사한다. `LinkedList`는 각 노드가 이전/다음 링크를 가진다. 그래서 단순 목록 처리에는 보통 `ArrayList`가 더 cache-friendly하고 실용적이다.

`Iterator`는 컬렉션 순회를 추상화한다. 대부분의 fail-fast iterator는 순회 중 구조 변경을 감지하면 `ConcurrentModificationException`을 던질 수 있다. 안전한 삭제는 iterator의 `remove`나 `removeIf`를 사용한다.

## 백엔드 실무 연결

DB에서 가져온 주문 목록을 userId로 빠르게 매칭하려면 `Map<Long, List<Order>>`를 만든다. 순서 보존이 중요하면 `LinkedHashMap`을 검토한다. 정렬된 범위가 필요하면 `TreeMap`이 맞다.

중복 쿠폰 코드 제거는 `Set`이 자연스럽지만, 입력 순서를 유지해야 하면 `LinkedHashSet`이 필요하다. 그냥 `HashSet`을 쓰면 iteration 순서가 보장되지 않아 응답 순서가 흔들릴 수 있다.

DTO 내부 리스트를 그대로 보관하면 호출자가 나중에 수정할 수 있다. 생성자에서 `List.copyOf`를 사용하면 객체 생성 이후 구조 변경을 막을 수 있다.

## 예시

```java
Map<Long, List<Order>> byUserId = new HashMap<>();
for (Order order : orders) {
    byUserId.computeIfAbsent(order.userId(), id -> new ArrayList<>()).add(order);
}

List<Order> userOrders = byUserId.getOrDefault(userId, List.of());
```

반복 탐색을 map 인덱스로 바꿔 사용자별 주문 조회 비용을 줄인다.

## 흔한 실수

- `HashSet` 순서에 의존한다.
  ```java
  return new ArrayList<>(new HashSet<>(codes)); // 응답 순서 흔들림
  ```
- mutable 객체를 `HashMap` key로 쓰고 필드를 바꾼다.
  ```java
  key.setUserId(2L);
  map.get(key); // 원래 bucket에서 못 찾을 수 있음
  ```
- 불변 리스트를 수정하려 한다.
  ```java
  List<String> names = List.of("a");
  names.add("b"); // UnsupportedOperationException
  ```

## 체크 질문

1. `List`, `Set`, `Map`은 각각 어떤 데이터 관계를 표현하는가?
2. `HashMap` key에 mutable field를 쓰면 왜 위험한가?
3. 순서 보존이 필요한 중복 제거에는 어떤 구현체가 어울리는가?
4. `List.copyOf`는 객체 내부 상태 보호에 어떻게 도움이 되는가?

## 요약

컬렉션 프레임워크는 목록, 집합, map, queue를 표준 인터페이스와 구현체로 제공한다. 구현체 선택은 조회, 삽입, 정렬, 순서 보존, 중복 허용, mutability 요구에 따라 달라진다. 백엔드에서는 N+1 조립, 응답 순서, 중복 제거, 내부 상태 보호에 컬렉션 선택이 직접 영향을 준다.

## 참고 출처

- [Oracle Java 21 Collection](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Collection.html): Java 컬렉션의 root interface와 기본 계약을 반영했다.
- [Oracle Java 21 HashMap](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/HashMap.html): hash 기반 map의 평균 성능과 key 계약 설명을 반영했다.
- [Oracle Java 21 List](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/List.html): list의 순서, 중복, 불변 factory method 관련 설명을 반영했다.

## 자체 검수

이 유닛은 List, Set, Map, Queue, Deque, HashMap, LinkedHashSet, iterator, immutable collection처럼 컬렉션 프레임워크 전용 용어로 구성했다. 흔한 실수도 순서 보장, mutable key, 불변 리스트 수정처럼 컬렉션 사용에서 직접 발생한다.
