# 트리, 힙

## 학습 목표

- 루트, 부모, 자식, 리프, 높이, 서브트리로 트리 구조를 설명할 수 있다.
- 이진 탐색 트리와 힙의 정렬 조건이 어떻게 다른지 구분할 수 있다.
- `TreeMap`과 `PriorityQueue`를 백엔드의 범위 조회, 우선순위 작업 처리에 연결할 수 있다.

## 핵심 개념

트리는 계층 관계를 표현하는 자료구조다. 가장 위 노드는 루트(root), 아래로 연결된 노드는 자식(child), 위쪽 노드는 부모(parent), 더 내려갈 노드가 없는 노드는 리프(leaf)다. 한 노드를 루트처럼 보면 그 아래는 서브트리(subtree)가 된다.

이진 탐색 트리(binary search tree)는 각 노드의 왼쪽 서브트리에 작은 key, 오른쪽 서브트리에 큰 key를 둔다. 균형이 잘 잡히면 검색, 삽입, 삭제가 O(log n)에 가깝지만, 한쪽으로 기울면 linked list처럼 O(n)이 될 수 있다. Java `TreeMap`은 Oracle 문서에서 Red-Black tree 기반 `NavigableMap` 구현이며 `containsKey`, `get`, `put`, `remove`에 log(n) 시간 비용을 보장한다고 설명된다. 이 내용을 정렬된 key 조회 설명에 반영했다.

힙(heap)은 "부모와 자식 사이의 우선순위"만 보장하는 트리다. min-heap에서는 부모 key가 자식 key보다 작거나 같아서 루트가 항상 최솟값이다. max-heap에서는 루트가 최댓값이다. 전체가 정렬된 구조는 아니므로 두 번째, 세 번째 원소의 전체 순서를 배열처럼 기대하면 안 된다.

Java `PriorityQueue`는 우선순위 힙을 제공한다. Oracle 문서는 head가 지정된 ordering에서 least element이고, `offer`, `poll`, `remove`, `add`는 O(log n), `peek`은 O(1)이라고 설명한다. 이 내용은 재시도 작업 큐 예시에 반영했다.

## 동작 원리

균형 트리 기반 map은 key 비교를 따라 왼쪽 또는 오른쪽 서브트리로 내려간다. 루트에서 리프까지의 높이가 낮게 유지되면 비교 횟수도 적다. `TreeMap.subMap(from, to)` 같은 범위 조회는 정렬된 key 순서를 이용해 특정 구간의 엔트리를 순회할 수 있다.

힙은 보통 배열로 표현한다. 인덱스 `i`의 자식은 `2*i + 1`, `2*i + 2` 위치에 놓을 수 있다. 새 원소를 넣으면 마지막에 추가한 뒤 부모와 비교하며 위로 올리는 sift-up을 수행한다. 루트를 꺼내면 마지막 원소를 루트로 옮긴 뒤 자식과 비교하며 아래로 내리는 sift-down을 수행한다.

트리와 힙은 모두 나무 모양이지만 목적이 다르다. 이진 탐색 트리는 "특정 key 찾기"와 "정렬 순회"에 강하고, 힙은 "현재 가장 우선순위가 높은 원소를 반복해서 꺼내기"에 강하다.

## 백엔드 실무 연결

정렬된 사용자 ID 범위를 자주 조회하거나 특정 시각 이후의 이벤트를 순서대로 훑어야 한다면 `TreeMap` 같은 정렬 map이 유용하다. 예를 들어 in-memory rate limit 테스트에서 timestamp를 key로 두고 오래된 구간을 제거할 수 있다.

재시도 작업, 예약 발송, 지연 큐는 힙과 잘 맞는다. "가장 빨리 실행할 작업" 하나만 반복해서 꺼내면 되므로 전체 목록을 매번 정렬할 필요가 없다. `PriorityQueue`는 삽입과 추출이 O(log n)이어서 작업 수가 커질수록 매번 `sort`하는 방식보다 안정적이다.

## 예시

```java
import java.time.Instant;
import java.util.PriorityQueue;

record RetryJob(String id, Instant runAt, int attempt) {}

class RetryScheduler {
    private final PriorityQueue<RetryJob> queue =
            new PriorityQueue<>((a, b) -> a.runAt().compareTo(b.runAt()));

    void schedule(RetryJob job) {
        queue.offer(job);
    }

    RetryJob pollReady(Instant now) {
        RetryJob first = queue.peek();
        if (first == null || first.runAt().isAfter(now)) {
            return null;
        }
        return queue.poll();
    }
}
```

이 코드는 예약 시간이 가장 빠른 작업을 루트에 둔다. `peek()`은 다음 실행 후보를 확인하고, `poll()`은 해당 작업을 꺼낸 뒤 heap property를 회복한다.

## 흔한 실수

- 힙을 정렬된 배열로 착각한다. 루트만 최우선 원소임을 보장하고 형제끼리 전체 순서를 보장하지 않는다.
- `PriorityQueue`에서 원소의 우선순위 필드를 삽입 후 변경한다. 내부 heap 위치가 자동으로 재조정되지 않는다.
- `TreeMap`의 key comparator가 equals와 충돌한다. 비교 결과가 0이면 map은 같은 key처럼 취급한다.
- 한쪽으로 기운 단순 BST를 균형 트리처럼 가정한다. 높이가 n이 되면 탐색도 O(n)이 된다.

## 체크 질문

1. 이진 탐색 트리와 min-heap의 노드 배치 규칙은 어떻게 다른가?
2. `PriorityQueue.peek()`과 `poll()`의 역할은 각각 무엇인가?
3. 정렬된 범위 조회에는 왜 `HashMap`보다 `TreeMap`이 어울리는가?
4. 힙 내부 배열이 완전히 정렬되어 있지 않아도 우선순위 큐가 동작하는 이유는 무엇인가?

## 요약

트리는 계층과 정렬된 탐색을 표현하는 데 강하다. 균형 트리 기반 `TreeMap`은 key 순서를 유지하고 log(n) 연산을 제공한다. 힙은 부모-자식 우선순위만 유지해 루트에서 최우선 원소를 빠르게 꺼낸다. 백엔드에서는 범위 조회에는 트리, 예약/재시도/우선순위 작업에는 힙을 우선 검토한다.

## 참고 출처

- [Oracle Java 21 TreeMap](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/TreeMap.html): Red-Black tree 기반 정렬 map과 주요 연산 log(n) 비용을 반영했다.
- [Oracle Java 21 PriorityQueue](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/PriorityQueue.html): heap 기반 우선순위 큐, head 의미, `offer`/`poll` O(log n), `peek` O(1)을 반영했다.
- [Open Data Structures - Heaps](https://opendatastructures.org/ods-java/10_Heaps.html): heap property와 배열 기반 heap 동작 설명을 보강했다.

## 자체 검수

이 유닛은 root, parent, child, leaf, subtree, Red-Black tree, heap property, sift-up, sift-down, priority queue처럼 트리와 힙에 묶인 개념을 중심으로 구성했다. 예시도 예약 재시도 작업을 `PriorityQueue`로 처리하므로 해시 테이블이나 그래프 유닛에 그대로 옮기면 의미가 맞지 않는다.
