# DFS / BFS

## 학습 목표

- DFS와 BFS의 탐색 순서, 자료구조, 시간복잡도를 비교할 수 있다.
- stack, queue, visited, frontier, shortest path, connected component를 설명할 수 있다.
- 권한 전파, 서비스 영향 범위, 계층 데이터 검증에 DFS/BFS를 적용할 수 있다.

## 핵심 개념

DFS(Depth-First Search)는 한 경로를 가능한 깊게 따라간 뒤 되돌아온다. 재귀 호출이나 stack으로 구현한다. cycle이 있는 그래프에서는 visited set이 없으면 같은 정점을 반복 방문할 수 있다.

BFS(Breadth-First Search)는 시작점에서 가까운 정점부터 레벨 단위로 퍼진다. queue를 사용하며, 가중치가 없는 그래프에서 간선 수 기준 최단 경로를 찾는 데 적합하다.

Wikipedia의 DFS 문서는 DFS가 branch를 가능한 깊게 탐색하고 stack으로 추적한다고 설명하며, 시간복잡도는 명시적 그래프에서 O(|V| + |E|)라고 정리한다. BFS 문서는 queue를 사용해 현재 깊이의 노드를 먼저 탐색하고, 가중치 없는 그래프에서 shortest path에 쓰인다고 설명한다. 이 차이를 본문과 예시에 반영했다.

## 동작 원리

DFS는 현재 정점을 방문 처리한 뒤 아직 방문하지 않은 이웃으로 들어간다. 더 갈 곳이 없으면 이전 정점으로 backtrack한다. 이 특성 때문에 cycle detection, topological sort, 모든 경로 탐색에 자주 쓰인다.

BFS는 시작 정점을 queue에 넣고, 하나를 꺼낼 때마다 방문하지 않은 이웃을 queue 뒤에 넣는다. queue에는 현재 탐색의 frontier가 들어 있다. 먼저 발견된 경로가 간선 수가 가장 적은 경로가 된다.

두 알고리즘 모두 인접 리스트로 표현된 그래프에서 각 정점과 간선을 한 번씩 처리하면 O(V + E) 시간이 든다. 공간은 visited와 stack 또는 queue 크기에 의해 O(V)가 될 수 있다.

## 백엔드 실무 연결

권한 상속 그래프에서 특정 역할이 포함하는 모든 권한을 찾으려면 DFS가 자연스럽다. 단, 역할 A가 B를 포함하고 B가 다시 A를 포함하는 cycle이 있으면 visited set 없이 끝나지 않는다.

서비스 장애 영향 범위는 BFS가 잘 맞다. gateway에서 시작해 1-hop, 2-hop downstream을 레벨별로 보면 장애 전파 범위와 우선순위를 설명하기 좋다.

조직도나 카테고리 트리의 유효성 검증에도 DFS/BFS가 쓰인다. 중복 부모, 순환 참조, 너무 깊은 depth를 탐색 중 발견할 수 있다.

## 예시

```java
import java.util.ArrayDeque;
import java.util.HashSet;
import java.util.List;
import java.util.Map;
import java.util.Queue;
import java.util.Set;

class RoleGraph {
    Set<String> collectPermissionsBfs(String role, Map<String, List<String>> edges) {
        Set<String> visited = new HashSet<>();
        Queue<String> queue = new ArrayDeque<>();
        queue.offer(role);
        visited.add(role);

        while (!queue.isEmpty()) {
            String current = queue.poll();
            for (String next : edges.getOrDefault(current, List.of())) {
                if (visited.add(next)) {
                    queue.offer(next);
                }
            }
        }
        return visited;
    }
}
```

이 코드는 role에서 출발해 연결된 권한/하위 역할을 레벨 순서로 방문한다. `visited.add(next)`가 false이면 이미 본 정점이므로 cycle을 끊는다.

## 흔한 실수

- 그래프에 cycle이 있는데 visited를 빼먹는다.
- 가중치가 있는 최단 경로 문제에 BFS를 그대로 쓴다.
- DFS 재귀 깊이를 제한하지 않아 stack overflow가 난다.
- BFS queue가 매우 커질 수 있는 wide graph의 메모리를 고려하지 않는다.
- 방향 그래프에서 역방향 간선을 자동으로 있다고 가정한다.

## 체크 질문

1. DFS는 왜 stack 또는 재귀와 잘 맞는가?
2. BFS가 가중치 없는 그래프에서 최단 경로를 찾을 수 있는 이유는 무엇인가?
3. DFS/BFS의 시간복잡도 O(V + E)에서 V와 E는 무엇인가?
4. 권한 그래프에서 visited set이 없으면 어떤 장애가 날 수 있는가?

## 요약

DFS는 깊게 들어갔다가 되돌아오는 탐색이고, BFS는 가까운 정점부터 퍼지는 탐색이다. DFS는 stack/재귀, BFS는 queue가 핵심 자료구조다. 백엔드에서는 권한 상속, 서비스 의존성, 카테고리 검증, 장애 영향 범위 분석에 직접 쓰이며 visited set은 cycle 방어의 핵심이다.

## 참고 출처

- [Depth-first search - Wikipedia](https://en.wikipedia.org/wiki/Depth-first_search): DFS의 깊이 우선 탐색 순서, stack 사용, O(V+E) 복잡도를 반영했다.
- [Breadth-first search - Wikipedia](https://en.wikipedia.org/wiki/Breadth-first_search): BFS의 queue, 레벨 순회, 가중치 없는 그래프 shortest path 설명을 반영했다.
- [Open Data Structures - Graph Traversal](https://opendatastructures.org/ods-java/12_3_Graph_Traversal.html): 그래프 순회 구현 관점과 visited 처리 설명을 보강했다.

## 자체 검수

이 유닛은 DFS, BFS, stack, queue, visited, frontier, backtracking, shortest path, connected component처럼 그래프 탐색 전용 용어를 중심으로 작성했다. 예시도 역할 그래프를 BFS로 순회하므로 이분 탐색이나 문자열 처리 문서로 재사용할 수 없다.
