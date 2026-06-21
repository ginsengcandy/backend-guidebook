# 그리디

## 학습 목표

- 그리디 알고리즘이 매 단계의 local optimum을 선택한다는 점을 설명할 수 있다.
- exchange argument, optimal substructure, counterexample의 의미를 이해한다.
- 백엔드 작업 배정, 구간 선택, 우선순위 처리에서 그리디가 맞는 경우와 위험한 경우를 구분한다.

## 핵심 개념

그리디 알고리즘은 현재 단계에서 가장 좋아 보이는 선택을 하고 과거 선택을 되돌리지 않는다. 이 방식이 항상 최적해를 보장하지는 않는다. 문제 구조가 그리디 선택을 허용해야 한다.

Wikipedia의 greedy algorithm 문서는 그리디가 각 단계에서 locally optimal choice를 하며 과거 선택을 reconsider하지 않는다고 설명한다. 또한 greedy correctness 증명에 exchange argument가 쓰인다고 정리한다. 이 유닛은 이 설명을 "선택 기준을 증명 없이 감으로 정하면 위험하다"는 실무 경고에 반영했다.

대표적인 성공 사례는 unweighted interval scheduling이다. 끝나는 시간이 가장 빠른 구간을 고르면 남은 시간에 더 많은 구간을 넣을 여지가 커진다. interval scheduling 문서는 earliest finishing time 선택이 최적해를 만든다는 greedy 설명을 제공하며, 이를 작업 예약 예시에 반영했다.

## 동작 원리

그리디는 후보 중 하나를 고르고, 그 선택과 충돌하는 후보를 제거한 뒤, 남은 문제에 같은 선택 규칙을 적용한다. 핵심은 "지금의 선택이 나중의 최적성을 망치지 않는다"는 점을 보여야 한다.

exchange argument는 임의의 최적해가 그리디 선택과 다를 때, 최적해의 첫 선택을 그리디 선택으로 바꿔도 나빠지지 않음을 보인다. 이 교환을 반복하면 그리디 해와 같은 최적해가 존재한다고 말할 수 있다.

그리디가 실패하는 문제도 많다. 가장 싼 배송 옵션을 매번 고르면 전체 묶음 배송 비용은 더 커질 수 있고, 가장 가까운 다음 지점만 고르는 경로 선택은 전체 최단 경로가 아닐 수 있다.

## 백엔드 실무 연결

서로 겹치지 않는 배치 작업 시간을 최대한 많이 넣고 싶다면 "가장 빨리 끝나는 작업부터 선택"하는 그리디가 유용하다. 작업 시간이 겹치면 뒤 작업을 실행할 수 없으므로 종료 시각이 빠른 작업을 고르는 것이 남은 선택지를 넓힌다.

캐시 eviction의 LRU는 "가장 오래 사용하지 않은 항목을 먼저 제거"하는 그리디에 가깝다. 다만 미래 접근 패턴을 모르면 최적 캐시 정책은 알 수 없으므로, LRU는 실용적 휴리스틱이지 모든 워크로드의 최적해가 아니다.

장애 대응 우선순위에서도 그리디 사고가 쓰인다. 가장 많은 고객에게 영향 주는 dependency부터 복구하는 선택은 합리적일 수 있지만, 근본 원인과 롤백 위험을 무시하면 단기 선택이 장기 복구를 방해한다.

## 예시

```java
import java.time.Instant;
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;

record Job(String id, Instant start, Instant end) {}

class JobSelector {
    List<Job> selectNonOverlapping(List<Job> jobs) {
        List<Job> sorted = jobs.stream()
                .sorted(Comparator.comparing(Job::end))
                .toList();

        List<Job> selected = new ArrayList<>();
        Instant lastEnd = Instant.MIN;
        for (Job job : sorted) {
            if (!job.start().isBefore(lastEnd)) {
                selected.add(job);
                lastEnd = job.end();
            }
        }
        return selected;
    }
}
```

종료 시각이 빠른 작업부터 고르면 다음 작업이 들어갈 공간을 많이 남긴다. 가중치가 없는 구간 선택에서는 이 선택 규칙이 최적해를 만든다.

## 흔한 실수

- "당장 가장 큰 값"을 고르면 항상 최적이라고 생각한다.
- 가중치가 있는 interval scheduling에 무가중치 그리디를 그대로 적용한다.
- counterexample을 만들어 보지 않고 선택 규칙을 확정한다.
- 정렬 기준이 그리디 증명과 다르다. 시작 시간이 빠른 순서는 구간 선택 최적해를 보장하지 않는다.
- 휴리스틱과 최적 알고리즘을 문서에서 구분하지 않는다.

## 체크 질문

1. 그리디 알고리즘이 과거 선택을 되돌리지 않는다는 말은 무엇을 뜻하는가?
2. exchange argument는 그리디 정당성을 어떻게 설명하는가?
3. interval scheduling에서 시작 시간이 아니라 종료 시간이 중요한 이유는 무엇인가?
4. LRU는 어떤 의미에서 그리디적이고, 왜 항상 최적은 아닌가?

## 요약

그리디는 매 단계에서 local optimum을 선택하는 알고리즘 전략이다. 빠르고 단순하지만, 문제 구조가 맞지 않으면 최적해를 놓친다. 백엔드에서는 작업 배정, 구간 선택, 캐시 eviction, 장애 우선순위 같은 의사결정에 쓰이지만 선택 기준의 증명 가능성이나 휴리스틱 한계를 분명히 해야 한다.

## 참고 출처

- [Greedy algorithm - Wikipedia](https://en.wikipedia.org/wiki/Greedy_algorithm): locally optimal choice, 선택을 되돌리지 않는 특성, exchange argument 설명을 반영했다.
- [Interval scheduling - Wikipedia](https://en.wikipedia.org/wiki/Interval_scheduling): earliest finishing time greedy가 무가중치 구간 선택에서 최적해를 만든다는 내용을 예시에 반영했다.
- [Optimal substructure - Wikipedia](https://en.wikipedia.org/wiki/Optimal_substructure): 그리디와 DP 판단에 필요한 optimal substructure 개념을 보강했다.

## 자체 검수

이 유닛은 local optimum, exchange argument, interval scheduling, earliest finish time, heuristic, counterexample처럼 그리디 고유 판단 기준을 중심으로 작성했다. 예시도 겹치지 않는 작업 선택 문제라서 이분 탐색이나 동적 계획법 문서에 그대로 붙이면 알고리즘 전략이 달라진다.
