# 재귀

## 학습 목표

- base case와 recursive case를 구분해 재귀 함수를 읽고 작성할 수 있다.
- call stack, stack frame, stack overflow가 재귀 깊이와 어떻게 연결되는지 이해한다.
- 트리형 데이터를 재귀와 반복문 중 어느 방식으로 순회할지 판단할 수 있다.

## 핵심 개념

재귀는 함수가 자기 자신을 호출해 같은 형태의 더 작은 문제를 푸는 방식이다. 재귀 함수는 반드시 종료 조건인 base case와 문제를 더 작게 만드는 recursive case를 가져야 한다.

재귀 호출이 일어나면 호출마다 call stack에 stack frame이 쌓인다. 각 frame은 매개변수, 지역 변수, 돌아갈 위치를 가진다. base case에 도달하면 가장 안쪽 호출부터 반환되며 stack이 풀린다.

Wikipedia의 recursion 문서는 재귀 함수가 base case와 recursive case로 구성되며, base case가 없거나 잘못되면 infinite recursion과 stack overflow가 발생할 수 있다고 설명한다. 이 내용은 종료 조건과 운영 장애 설명에 반영했다.

재귀는 트리, 디렉터리, 댓글, 조직도처럼 구조 자체가 반복적으로 중첩되는 데이터에 잘 맞는다. 하지만 입력 깊이가 외부 데이터에 의해 결정된다면 stack overflow 위험을 함께 봐야 한다.

## 동작 원리

팩토리얼 `factorial(n)`은 `n * factorial(n - 1)`로 더 작은 문제를 호출하고, `n <= 1`에서 멈춘다. 트리 순회는 현재 노드를 처리한 뒤 자식 노드에 같은 순회 함수를 적용한다.

재귀는 코드가 짧아지지만 숨은 메모리 비용이 있다. 반복문은 명시적인 stack이나 queue를 자료구조로 들고 가고, 재귀는 언어 런타임의 call stack을 사용한다.

divide and conquer도 재귀와 자주 연결된다. merge sort처럼 문제를 나누고, 작은 문제를 풀고, 결과를 합친다. 다만 모든 재귀가 DP나 분할 정복은 아니다. 같은 하위 문제를 반복 계산하면 DP 후보가 되고, 독립 하위 문제를 나누면 분할 정복에 가깝다.

## 백엔드 실무 연결

카테고리 트리, 댓글 대댓글, 조직도, 메뉴 권한은 재귀로 자연스럽게 표현된다. 루트 카테고리에서 자식을 따라가며 DTO를 만들면 코드 구조가 데이터 구조와 닮는다.

하지만 사용자가 만들 수 있는 계층 깊이에 제한이 없으면 위험하다. 잘못된 부모 참조로 cycle이 생기거나 깊이 100,000짜리 체인이 들어오면 재귀는 stack overflow를 만들 수 있다. 이 경우 visited set, max depth, 반복문 기반 stack을 고려한다.

백엔드 API에서는 재귀 결과가 JSON으로 직렬화될 때도 조심해야 한다. 양방향 연관관계가 재귀적으로 참조되면 serializer가 끝없이 객체를 따라갈 수 있다.

## 예시

```java
import java.util.ArrayList;
import java.util.List;

record Category(long id, String name, List<Category> children) {}
record CategoryDto(long id, String name, List<CategoryDto> children) {}

class CategoryMapper {
    CategoryDto toDto(Category category, int depth) {
        if (depth > 20) {
            throw new IllegalArgumentException("category tree is too deep");
        }

        List<CategoryDto> childDtos = new ArrayList<>();
        for (Category child : category.children()) {
            childDtos.add(toDto(child, depth + 1));
        }
        return new CategoryDto(category.id(), category.name(), childDtos);
    }
}
```

이 코드는 카테고리 트리의 recursive case가 자식 카테고리 변환이고, 방어적 base case로 최대 depth를 둔다. 실제 서비스에서는 cycle 탐지를 위한 visited set도 함께 고려한다.

## 흔한 실수

- base case가 없거나 입력을 줄이지 않아 무한 재귀가 된다.
- 외부 입력으로 만들어진 깊은 트리를 제한 없이 재귀 순회한다.
- 재귀 중 DB 조회를 호출해 깊이만큼 쿼리가 증가한다.
- 양방향 객체 참조를 그대로 JSON 변환해 serializer 재귀를 만든다.
- tail recursion 최적화를 Java가 항상 해준다고 착각한다.

## 체크 질문

1. 재귀 함수에서 base case와 recursive case는 각각 어떤 역할을 하는가?
2. 재귀 깊이가 깊어지면 call stack에는 어떤 일이 생기는가?
3. 카테고리 트리를 재귀로 순회할 때 cycle과 depth를 왜 방어해야 하는가?
4. 재귀와 명시적 stack을 쓰는 반복문은 메모리 사용 위치가 어떻게 다른가?

## 요약

재귀는 같은 형태의 작은 문제를 자기 자신에게 맡기는 방식이다. base case가 종료를 보장하고 recursive case가 문제를 줄인다. 백엔드에서는 트리형 데이터 변환에 유용하지만, 깊이 제한, cycle 탐지, stack overflow, 재귀 중 DB 호출을 반드시 확인해야 한다.

## 참고 출처

- [Recursion - Wikipedia](https://en.wikipedia.org/wiki/Recursion_%28computer_science%29): base case, recursive case, infinite recursion, stack overflow 설명을 반영했다.
- [Open Data Structures - Graph Traversal](https://opendatastructures.org/ods-java/12_3_Graph_Traversal.html): DFS 재귀/반복 순회 관점을 트리 순회와 call stack 설명에 참고했다.
- [Oracle Java 21 StackOverflowError](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/StackOverflowError.html): Java에서 stack overflow가 오류로 드러나는 점을 실무 위험 설명에 반영했다.

## 자체 검수

이 유닛은 base case, recursive case, call stack, stack frame, stack overflow, depth, cycle처럼 재귀 실행 구조에 집중했다. 예시도 카테고리 트리 DTO 변환과 깊이 제한이어서 정렬, 탐색, 문자열 처리 유닛에 그대로 쓰기 어렵다.
