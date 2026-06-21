# 조건문, 반복문

## 학습 목표

- `if`, `switch`, `for`, enhanced for, `while`, `do-while`의 실행 흐름을 설명할 수 있다.
- guard clause, short-circuit, break/continue, loop invariant를 코드 리뷰에서 사용할 수 있다.
- 백엔드 validation, paging loop, retry loop에서 종료 조건과 예외 경로를 안전하게 설계할 수 있다.

## 핵심 개념

조건문은 boolean 결과에 따라 실행 경로를 나눈다. `if/else`는 범위나 복합 조건에 유연하고, `switch`는 특정 값에 따른 분기에 적합하다. Java의 최신 switch expression은 값을 반환할 수 있어 상태별 결과 매핑을 더 명확하게 작성할 수 있다.

반복문은 같은 작업을 조건이 만족되는 동안 반복한다. `for`는 반복 횟수나 인덱스가 명확할 때, enhanced for는 컬렉션 전체 순회에, `while`은 외부 상태가 끝을 결정할 때 자연스럽다. `do-while`은 본문을 최소 한 번 실행해야 할 때 쓴다.

Guard clause는 실패 조건을 앞에서 반환하거나 예외로 처리해 중첩을 줄인다. 백엔드 validation에서는 필수 값 누락, 권한 부족, 상태 불일치를 초기에 잘라내면 정상 흐름이 읽기 쉬워진다.

## 동작 원리

`if` 조건은 위에서 아래로 평가된다. `else if` 체인에서 앞 조건이 true이면 뒤 조건은 평가되지 않는다. 조건 순서가 성능과 안전성에 영향을 준다. 예를 들어 null 체크를 먼저 해야 뒤에서 method를 호출할 수 있다.

반복문은 초기화, 조건 확인, 본문 실행, 증감/상태 변경, 조건 재확인의 순서로 움직인다. 종료 조건이 바뀌지 않으면 무한 루프가 된다. 외부 API pagination에서는 `nextCursor`가 이전과 같은 값으로 반복되는 방어도 필요하다.

`break`는 반복을 끝내고, `continue`는 현재 iteration을 건너뛴다. 둘 다 유용하지만 중첩 루프에서 남발하면 흐름을 추적하기 어렵다. 복잡한 반복은 작은 method로 분리하는 편이 낫다.

## 백엔드 실무 연결

조건문은 비즈니스 규칙을 드러낸다. 주문 취소 가능 여부를 `if (paid && !shipped && !refunded)`처럼 흩뿌리면 규칙 변경 때 누락이 생긴다. `order.canCancel()`처럼 도메인 객체 안에 조건을 모으면 읽기 쉽다.

반복문은 외부 시스템 연동에서 자주 위험해진다. 페이지 API를 끝까지 긁어오는 loop는 `nextToken`, 최대 페이지 수, timeout, 중복 token 방어가 있어야 한다. retry loop는 최대 횟수, backoff, 재시도 가능한 예외 종류를 구분해야 한다.

컬렉션 순회 중 원소를 삭제할 때는 iterator나 `removeIf`를 사용한다. enhanced for 중 `list.remove()`를 호출하면 `ConcurrentModificationException`이 날 수 있다.

## 예시

```java
List<Order> fetchAll(OrderClient client) {
    List<Order> result = new ArrayList<>();
    String cursor = null;

    for (int page = 0; page < 100; page++) {
        Page<Order> response = client.fetch(cursor);
        result.addAll(response.items());

        String next = response.nextCursor();
        if (next == null || next.equals(cursor)) {
            break;
        }
        cursor = next;
    }
    return result;
}
```

이 반복문은 최대 페이지 수와 cursor 반복 방어를 둔다. 외부 API가 잘못된 `nextCursor`를 반환해도 무한 루프에 빠지지 않는다.

## 흔한 실수

- null 체크보다 method 호출을 먼저 한다.
  ```java
  if (user.getEmail().endsWith("@example.com") && user != null) { }
  ```
- pagination 종료 조건을 외부 응답에만 맡긴다.
  ```java
  while (cursor != null) {
      cursor = client.fetch(cursor).nextCursor(); // 같은 cursor 반복 가능
  }
  ```
- enhanced for 중 리스트를 직접 수정한다.
  ```java
  for (Order order : orders) {
      if (order.canceled()) orders.remove(order);
  }
  ```

## 체크 질문

1. Guard clause가 중첩 조건문을 줄이는 방식은 무엇인가?
2. 외부 API pagination loop에 최대 페이지 수가 필요한 이유는 무엇인가?
3. `break`와 `continue`는 반복 흐름을 각각 어떻게 바꾸는가?
4. enhanced for 중 컬렉션을 수정하면 어떤 문제가 생길 수 있는가?

## 요약

조건문은 실행 경로를 나누고 반복문은 조건이 유지되는 동안 작업을 반복한다. 백엔드에서는 validation, 상태 전이, pagination, retry, batch loop에서 종료 조건과 예외 경로가 특히 중요하다. 반복이 외부 시스템 응답에 의존할 때는 최대 횟수와 중복 응답 방어를 반드시 둔다.

## 참고 출처

- [Oracle Java Tutorial - Control Flow Statements](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/flow.html): `if`, `switch`, `while`, `for`, branching statements의 기본 동작을 반영했다.
- [Oracle Java 21 ConcurrentModificationException](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ConcurrentModificationException.html): 순회 중 구조 변경 위험을 흔한 실수에 반영했다.
- [Oracle Java 21 Iterable](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Iterable.html): enhanced for가 iterable 순회와 연결되는 점을 반영했다.

## 자체 검수

이 유닛은 `if`, `switch`, `for`, `while`, guard clause, break, continue, loop termination, pagination loop처럼 조건/반복 제어 흐름 중심으로 작성했다. 흔한 실수도 종료 조건과 순회 중 수정 문제라 클래스나 예외 처리 유닛과 구별된다.
