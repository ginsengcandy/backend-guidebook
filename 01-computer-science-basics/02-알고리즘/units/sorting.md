# 정렬

## 학습 목표

- 비교 정렬, 안정 정렬, 제자리 정렬, 시간복잡도 차이를 설명할 수 있다.
- quick sort, merge sort, heap sort, TimSort의 선택 기준을 구분할 수 있다.
- Java `Arrays.sort`, `Collections.sort`, DB `ORDER BY`를 백엔드 정렬 요구사항과 연결할 수 있다.

## 핵심 개념

정렬은 원소를 comparator나 natural ordering에 따라 재배치하는 알고리즘이다. 정렬 기준은 숫자 크기, 생성 시각, 우선순위, 복합 키처럼 다양하다.

비교 정렬은 두 원소를 비교해 순서를 정한다. merge sort는 분할 후 병합하며 안정 정렬이 가능하고 O(n log n) 시간이 든다. quick sort는 pivot을 기준으로 partition하지만 pivot 선택이 나쁘면 최악 O(n^2)이 될 수 있다. heap sort는 heap property를 이용해 O(n log n)에 정렬하며 추가 공간이 적은 편이다.

안정 정렬(stable sort)은 비교 결과가 같은 원소의 기존 상대 순서를 보존한다. 예를 들어 가입일로 이미 정렬된 사용자 목록을 등급으로 다시 안정 정렬하면 같은 등급 안에서는 가입일 순서가 유지된다.

Oracle `Arrays` 문서는 배열 조작 메서드가 sorting과 searching을 포함하며, 구현 설명은 specification이 아니라 implementation note이고 `sort(Object[])`는 반드시 stable이어야 한다고 설명한다. Open Data Structures의 sorting algorithms 장은 merge sort, quick sort, heap sort 같은 대표 정렬 알고리즘의 비용 비교를 확인하는 출처로 반영했다.

## 동작 원리

merge sort는 배열을 절반으로 나누고 각 부분을 정렬한 뒤 두 정렬된 목록을 merge한다. 병합 단계에서 두 포인터가 작은 원소를 차례로 결과에 넣는다. 추가 배열이 필요하지만 안정 정렬을 만들기 쉽다.

quick sort는 pivot보다 작은 원소와 큰 원소로 partition한다. partition이 균형 잡히면 깊이가 log n 정도지만, 이미 정렬된 데이터와 나쁜 pivot 정책이 만나면 깊이가 n에 가까워진다.

heap sort는 먼저 전체 원소를 heap으로 만들고 루트의 최댓값 또는 최솟값을 반복해서 꺼낸다. 매번 heap을 복구하므로 정렬 전체가 O(n log n)에 머문다.

## 백엔드 실무 연결

백엔드에서는 애플리케이션에서 정렬할지 DB에서 정렬할지 먼저 정해야 한다. DB 인덱스가 `created_at DESC, id DESC` 순서를 지원하면 `ORDER BY`를 DB에 맡기는 편이 페이지네이션과 잘 맞는다. 이미 메모리로 가져온 작은 결과를 화면 표시용으로 재정렬하는 정도라면 Java 정렬이 간단하다.

정렬은 페이징과 같이 봐야 한다. 전체 100만 건을 애플리케이션으로 가져와 정렬한 뒤 20개만 응답하면 네트워크, 메모리, CPU를 모두 낭비한다. 반대로 여러 외부 API 결과를 합친 뒤 최종 우선순위로 상위 10개만 보여주는 경우에는 메모리 정렬이나 priority queue가 필요할 수 있다.

안정 정렬은 다중 정렬 조건에서 실수 예방에 도움이 된다. 하지만 실무에서는 comparator에 모든 기준을 명시하는 편이 더 안전하다.

## 예시

```java
import java.time.Instant;
import java.util.Comparator;
import java.util.List;

record Ticket(long id, String priority, Instant createdAt) {}

class TicketSorter {
    List<Ticket> sortForQueue(List<Ticket> tickets) {
        return tickets.stream()
                .sorted(Comparator
                        .comparing(Ticket::priority)
                        .thenComparing(Ticket::createdAt)
                        .thenComparingLong(Ticket::id))
                .toList();
    }
}
```

이 코드는 priority, createdAt, id를 명시적으로 비교한다. 같은 priority에서 기존 순서에 기대지 않고 tie-breaker를 둬 페이지 이동 중 순서가 흔들리는 문제를 줄인다.

## 흔한 실수

- comparator가 일관되지 않아 같은 데이터도 실행마다 순서가 흔들린다.
- DB 페이징 후 애플리케이션에서 다시 정렬해 페이지 전체 순서를 깨뜨린다.
- quick sort의 평균 성능만 보고 최악 O(n^2) 가능성을 무시한다.
- 안정 정렬이 필요한 요구사항에서 unstable sort를 사용한다.
- 정렬 기준에 고유 tie-breaker를 넣지 않아 같은 createdAt 데이터가 페이지 사이에서 중복 또는 누락된다.

## 체크 질문

1. 안정 정렬은 어떤 상황에서 백엔드 응답 순서 안정성에 도움이 되는가?
2. merge sort와 quick sort의 최악 시간복잡도 차이는 무엇인가?
3. DB `ORDER BY`와 Java 정렬 중 무엇을 선택할지 판단하는 기준은 무엇인가?
4. 페이징 정렬에서 `id` 같은 tie-breaker가 필요한 이유는 무엇인가?

## 요약

정렬은 비교 기준에 따라 원소 순서를 재배치하는 알고리즘이다. merge sort, quick sort, heap sort는 시간/공간/안정성 특성이 다르고, Java와 DB는 각자 다른 정렬 실행 위치를 제공한다. 백엔드에서는 정렬 기준의 일관성, 페이징 안정성, 데이터 이동 비용을 함께 봐야 한다.

## 참고 출처

- [Oracle Java 21 Arrays](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Arrays.html): Java 배열 유틸리티가 sorting/searching을 제공하며 객체 배열 정렬의 안정성 요구가 있음을 반영했다.
- [Oracle Java 21 Collections](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Collections.html): collection 정렬과 comparator 기반 정렬 사용을 Java 예시에 반영했다.
- [Open Data Structures - Sorting Algorithms](https://opendatastructures.org/ods-java/11_Sorting_Algorithms.html): merge sort, quick sort, heap sort의 알고리즘별 비용 설명을 보강했다.

## 자체 검수

이 유닛은 comparator, stable sort, quick sort, merge sort, heap sort, pivot, partition, `ORDER BY`처럼 정렬 전용 용어와 사례로 구성했다. 예시도 티켓 정렬 기준과 tie-breaker를 다루므로 탐색이나 재귀 문서에 그대로 붙일 수 없다.
