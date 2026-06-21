# 그래프

## 학습 목표

- 정점, 간선, 방향 그래프, 무방향 그래프, 가중치, 경로, 사이클을 설명할 수 있다.
- 인접 리스트와 인접 행렬의 공간/조회 특성을 비교할 수 있다.
- 서비스 의존성, 권한 관계, 추천 관계를 그래프로 모델링할 수 있다.

## 핵심 개념

그래프는 정점(vertex)과 간선(edge)으로 관계를 표현한다. 정점은 사용자, 서비스, 권한, 페이지 같은 대상이 될 수 있고, 간선은 팔로우, 호출, 상속, 이동 가능성 같은 관계가 된다.

방향 그래프(directed graph)는 간선에 방향이 있다. `payment -> order`는 payment가 order를 호출한다는 뜻이고, 반대 호출을 자동으로 의미하지 않는다. 무방향 그래프(undirected graph)는 양방향 관계를 하나의 간선으로 둔다. 가중치 그래프(weighted graph)는 간선에 비용, 거리, 지연 시간, 위험도 같은 값을 붙인다.

그래프 저장 방식은 대표적으로 인접 리스트와 인접 행렬이 있다. 인접 리스트는 각 정점마다 연결된 이웃 목록을 저장한다. 간선이 적은 sparse graph에 유리하다. 인접 행렬은 `V x V` 표에 연결 여부나 가중치를 저장한다. 두 정점 사이 간선 존재 여부는 빠르게 확인하지만, 정점 수가 커지면 공간이 많이 든다.

Open Data Structures의 graph 장은 adjacency matrix와 adjacency list를 그래프 표현의 핵심 방식으로 다룬다. 이 유닛은 그 구분을 바탕으로 백엔드 서비스 의존성 그래프가 보통 sparse하므로 인접 리스트가 자연스럽다는 설명을 넣었다.

## 동작 원리

인접 리스트에서 `A`의 이웃을 찾으려면 `adj.get("A")`를 읽는다. `A`가 호출하는 서비스 목록, 사용자가 팔로우하는 대상, 역할이 포함하는 권한 목록처럼 "한 정점에서 나가는 간선"을 찾는 작업이 빠르다.

인접 행렬에서는 `matrix[a][b]`를 확인해 `a -> b` 간선이 있는지 바로 알 수 있다. 하지만 정점이 10,000개면 가능한 칸이 100,000,000개가 되므로 실제 간선이 적은 시스템에서는 낭비가 커진다.

그래프 탐색은 경로와 영향 범위를 찾는다. BFS는 가까운 단계부터 퍼져 나가므로 "이 장애가 한 홉, 두 홉 뒤 어디까지 전파되는가"를 보기 좋다. DFS는 한 경로를 깊게 따라가므로 cycle detection이나 위상 정렬의 기반이 된다.

## 백엔드 실무 연결

마이크로서비스 의존성은 방향 그래프다. `api-gateway -> user-service -> auth-db`처럼 간선을 두면 특정 서비스 장애가 어느 downstream으로 전파되는지 탐색할 수 있다.

권한 모델도 그래프가 된다. `ADMIN -> MANAGER -> USER`처럼 역할 상속이 있거나, 리소스별 권한이 부모 조직에서 자식 프로젝트로 전파된다면 경로 탐색이 필요하다. 이때 cycle이 생기면 권한 계산이 끝나지 않거나 과도한 권한이 부여될 수 있다.

추천 시스템의 사용자-상품 관계는 bipartite graph로 볼 수 있다. 사용자와 상품을 서로 다른 정점 집합으로 두고 구매, 조회, 장바구니 간선을 붙이면 "같은 상품을 본 사용자" 같은 후보를 찾을 수 있다.

## 예시

```java
import java.util.ArrayDeque;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.HashSet;
import java.util.List;
import java.util.Map;
import java.util.Queue;
import java.util.Set;

class ServiceImpact {
    private final Map<String, List<String>> downstream = new HashMap<>();

    void dependsOn(String caller, String callee) {
        downstream.computeIfAbsent(caller, k -> new ArrayList<>()).add(callee);
    }

    Set<String> impactedBy(String failedService) {
        Set<String> visited = new HashSet<>();
        Queue<String> queue = new ArrayDeque<>();
        queue.offer(failedService);
        visited.add(failedService);

        while (!queue.isEmpty()) {
            String current = queue.poll();
            for (String next : downstream.getOrDefault(current, List.of())) {
                if (visited.add(next)) {
                    queue.offer(next);
                }
            }
        }
        return visited;
    }
}
```

이 코드는 인접 리스트와 BFS로 장애 전파 범위를 찾는다. `visited`는 cycle이 있어도 같은 서비스를 반복 방문하지 않게 막는다.

## 흔한 실수

- 방향 간선을 무방향처럼 해석한다. 호출 관계, 권한 상속, 데이터 흐름은 방향을 틀리면 분석 결과가 뒤집힌다.
- 간선이 적은 그래프에 인접 행렬을 사용한다. 정점 수가 커지면 대부분 빈 칸인데 메모리만 사용한다.
- 탐색에서 `visited`를 빼먹는다. cycle이 있는 서비스 의존성에서 무한 루프가 난다.
- 가중치가 있는 문제에 단순 BFS를 적용한다. 지연 시간이나 비용이 다르면 Dijkstra 같은 최단 경로 알고리즘이 필요할 수 있다.

## 체크 질문

1. 서비스 호출 관계는 왜 보통 방향 그래프로 모델링하는가?
2. 인접 리스트가 sparse graph에 유리한 이유는 무엇인가?
3. BFS가 장애 영향 범위 분석에 어울리는 이유는 무엇인가?
4. 그래프 탐색에서 `visited` 집합이 없으면 어떤 문제가 생기는가?

## 요약

그래프는 정점과 간선으로 관계를 모델링한다. 방향, 가중치, cycle, 경로 여부에 따라 해석과 알고리즘이 달라진다. 인접 리스트는 실제 연결만 저장해 서비스 의존성처럼 간선이 적은 구조에 잘 맞고, 인접 행렬은 간선 존재 여부를 즉시 확인할 때 유리하다. 백엔드에서는 장애 전파, 권한 상속, 추천 관계, 배포 영향 분석에 그래프 사고가 직접 쓰인다.

## 참고 출처

- [Open Data Structures - Graphs](https://opendatastructures.org/ods-java/12_Graphs.html): adjacency matrix와 adjacency list를 그래프 표현으로 다루는 내용을 반영했다.
- [Adjacency list - Wikipedia](https://en.wikipedia.org/wiki/Adjacency_list): 각 정점에 이웃 정점 목록을 연결하는 표현 방식을 인접 리스트 설명에 반영했다.
- [NIST Dictionary of Algorithms and Data Structures](https://xlinux.nist.gov/dads/): vertex, edge, graph 관련 용어 정의를 확인하는 기준으로 참고했다.

## 자체 검수

이 유닛은 vertex, edge, directed graph, weighted graph, adjacency list, adjacency matrix, BFS, cycle, visited처럼 그래프 전용 개념을 중심으로 작성했다. 예시도 서비스 의존성 그래프에서 BFS로 장애 영향 범위를 찾는 코드라서 선형 자료구조나 해시 테이블 유닛에 붙이면 맥락이 맞지 않는다.
