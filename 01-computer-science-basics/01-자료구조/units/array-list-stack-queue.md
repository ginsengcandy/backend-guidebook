# 배열, 리스트, 스택, 큐

## 학습 목표

- 배열의 인덱스 접근과 리스트의 삽입/삭제 비용 차이를 설명할 수 있다.
- `ArrayList`, `LinkedList`, `ArrayDeque`를 스택과 큐 용도에 맞게 선택할 수 있다.
- capacity, resize, amortized constant time, LIFO, FIFO, deque 용어를 백엔드 코드 리뷰에서 사용할 수 있다.

## 핵심 개념

배열은 같은 타입의 원소를 연속된 공간에 두고 인덱스로 접근하는 구조다. `arr[10]`처럼 위치를 알면 바로 접근할 수 있지만, 중간에 값을 끼워 넣으려면 뒤쪽 원소를 이동해야 한다.

동적 배열은 내부 배열의 capacity를 가지고 있다가 공간이 부족하면 더 큰 배열을 만들고 기존 원소를 복사한다. Java `ArrayList`가 이 방식이다. Oracle 문서는 `get`, `set`, `size`가 상수 시간이고, 끝에 추가하는 `add`는 amortized constant time이라고 설명한다. 이 내용은 "가끔 resize가 비싸지만 여러 번의 추가 비용을 평균 내면 싸다"는 설명에 반영했다.

연결 리스트는 노드가 값과 다음/이전 노드 참조를 가진다. Java `LinkedList`는 doubly-linked list이며 `List`, `Deque`, `Queue` 인터페이스를 구현한다. Oracle 문서의 "인덱스 접근은 앞 또는 뒤에서 가까운 쪽부터 순회한다"는 설명을 반영해, 연결 리스트가 무조건 빠른 리스트가 아니라는 점을 강조한다.

스택은 LIFO(Last-In, First-Out) 구조다. 마지막에 넣은 작업이 먼저 나온다. 큐는 FIFO(First-In, First-Out) 구조다. 먼저 들어온 요청, 메시지, 작업을 먼저 처리한다. 덱(deque)은 양쪽 끝에서 삽입과 삭제가 가능해 스택과 큐를 모두 표현할 수 있다.

## 동작 원리

`ArrayList`에 `add(e)`를 호출하면 남은 capacity가 있을 때는 마지막 칸에 원소를 넣고 size만 증가시킨다. capacity가 부족하면 더 큰 내부 배열을 만들고 기존 원소를 복사한 뒤 새 원소를 넣는다. 그래서 끝 추가는 평균적으로 빠르지만, 특정 순간에는 복사 비용이 발생한다.

`ArrayList.add(0, e)`는 앞쪽에 자리를 만들기 위해 기존 원소를 한 칸씩 뒤로 민다. 반대로 `ArrayDeque.addLast(e)`와 `pollFirst()`는 원형 버퍼처럼 head/tail 위치를 움직여 큐 연산을 처리한다. Java 문서에서 `ArrayDeque`는 양 끝 연산에 적합한 deque 구현으로 제공되므로, 단순 스택/큐에는 오래된 `Stack`보다 `ArrayDeque`를 우선 고려한다.

`LinkedList`는 각 노드가 이전/다음 노드 링크를 가진다. 이미 노드 위치를 알고 있다면 연결만 바꾸면 삽입/삭제가 가능하지만, `get(50000)`처럼 인덱스만 있으면 해당 위치까지 노드를 따라가야 한다.

## 백엔드 실무 연결

API 서버에서 최근 100개의 요청 ID만 보관하려면 `ArrayDeque`가 잘 맞다. 앞에서 제거하고 뒤에 추가하는 작업이 반복되기 때문이다. 반대로 사용자 목록을 페이지 단위로 조회한 뒤 인덱스로 접근하거나 JSON 배열로 변환하는 흐름은 `ArrayList`가 자연스럽다.

작업 큐를 직접 메모리에 둘 때는 FIFO 의미가 중요하다. 먼저 들어온 이메일 발송 작업을 먼저 처리해야 한다면 `Queue<Job>`로 모델링하고 `offer`, `poll`, `peek` 같은 큐 메서드를 사용해야 코드 의도가 분명해진다.

연결 리스트는 "중간 삽입이 빠르다"는 말만 보고 선택하면 실패하기 쉽다. 백엔드 코드에서 중간 위치를 찾기 위해 매번 순회한다면 검색 비용이 삽입 비용보다 커진다. 그래서 대부분의 일반 목록 처리에는 `ArrayList`, 양 끝 삽입/삭제에는 `ArrayDeque`가 더 자주 맞는다.

## 예시

```java
import java.util.ArrayDeque;
import java.util.ArrayList;
import java.util.Deque;
import java.util.List;
import java.util.Queue;

class RequestHistory {
    private final Deque<String> recentRequestIds = new ArrayDeque<>();
    private final int limit = 100;

    void record(String requestId) {
        if (recentRequestIds.size() == limit) {
            recentRequestIds.removeFirst();
        }
        recentRequestIds.addLast(requestId);
    }
}

class PageResult {
    List<String> userNames(List<User> users) {
        List<String> names = new ArrayList<>(users.size());
        for (User user : users) {
            names.add(user.name());
        }
        return names;
    }
}
```

`RequestHistory`는 앞에서 제거하고 뒤에 추가하므로 deque의 head/tail 연산이 어울린다. `PageResult`는 결과 개수를 대략 알고 순서대로 추가하므로 `ArrayList` 초기 capacity를 지정하는 편이 resize를 줄인다.

## 흔한 실수

- `ArrayList` 앞쪽에 계속 삽입하면서 큐처럼 사용한다. 앞 원소 제거와 이동 비용 때문에 요청량이 많아질수록 느려진다.
- `LinkedList`가 모든 삽입/삭제에 빠르다고 생각한다. 위치를 찾는 traversal 비용을 빼먹은 판단이다.
- 스택 용도에 `Stack`을 습관적으로 쓴다. 동기화와 오래된 API 특성 때문에 일반적인 단일 스레드 스택에는 `ArrayDeque`가 더 명확하다.
- 빈 큐에서 `remove()`를 호출해 예외를 만든다. 실패 가능성을 값으로 다루려면 `poll()`을 사용한다.

## 체크 질문

1. `ArrayList.get(i)`는 왜 빠르고, `ArrayList.add(0, e)`는 왜 느릴 수 있는가?
2. `LinkedList.get(index)`가 배열처럼 바로 접근하지 못하는 이유는 무엇인가?
3. LIFO와 FIFO가 각각 어울리는 백엔드 작업 예시는 무엇인가?
4. `ArrayDeque`가 요청 ID 최근 목록에 적합한 이유는 무엇인가?

## 요약

배열과 `ArrayList`는 인덱스 접근과 순차 추가에 강하다. `LinkedList`는 노드 연결을 바꾸는 구조지만, 위치 탐색 비용을 함께 봐야 한다. 스택은 LIFO, 큐는 FIFO, 덱은 양쪽 끝 연산을 표현한다. 백엔드에서는 "목록", "최근 항목", "작업 대기열"의 접근 패턴을 먼저 보고 자료구조를 고른다.

## 참고 출처

- [Oracle Java 21 ArrayList](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ArrayList.html): `ArrayList`가 resizable-array 구현이며 `get`, `set`, `size`는 상수 시간, 끝 `add`는 amortized constant time이라는 설명을 반영했다.
- [Oracle Java 21 LinkedList](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/LinkedList.html): `LinkedList`가 doubly-linked list이고 `List`, `Deque`, `Queue`를 구현하며 인덱스 접근 시 앞/뒤 중 가까운 곳부터 순회한다는 내용을 반영했다.
- [Open Data Structures - Array-Based Lists](https://opendatastructures.org/ods-java/2_Array_Based_Lists.html): 배열 기반 리스트의 resize와 원소 이동 비용을 설명하는 데 참고했다.

## 자체 검수

이 유닛은 capacity, resize, index access, node traversal, LIFO, FIFO, deque처럼 배열/리스트/스택/큐 전용 용어와 동작을 중심으로 작성했다. 예시도 최근 요청 ID 보관과 페이지 결과 생성처럼 양 끝 연산과 순차 추가 선택을 직접 보여주므로 다른 자료구조 유닛에 그대로 붙일 수 없다.
