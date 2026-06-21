# 동적 계획법 기초

## 학습 목표

- overlapping subproblems와 optimal substructure를 구분할 수 있다.
- memoization, tabulation, state, transition, base case로 DP 풀이를 설명할 수 있다.
- 백엔드 요금 계산, 쿠폰 조합, 문자열 거리 계산에서 DP가 쓰일 수 있는 지점을 찾는다.

## 핵심 개념

동적 계획법(Dynamic Programming, DP)은 큰 문제를 작은 하위 문제로 나누고, 하위 문제의 결과를 저장해 재사용하는 전략이다. 같은 하위 문제가 반복해서 등장하는 overlapping subproblems와, 최적해가 하위 문제의 최적해로 구성되는 optimal substructure가 핵심 조건이다.

Wikipedia의 dynamic programming 문서는 DP가 복잡한 문제를 더 단순한 subproblem으로 나누며, top-down memoization과 bottom-up tabulation 두 접근이 있다고 설명한다. overlapping subproblems 문서는 피보나치 재귀가 같은 값을 반복 계산하며 memoization으로 개선된다는 예를 든다. 이 유닛은 이 내용을 state 저장과 중복 계산 제거 설명에 반영했다.

DP에서 state는 하위 문제를 식별하는 값이다. transition은 작은 state에서 큰 state를 계산하는 규칙이다. base case는 더 쪼개지 않아도 답을 아는 시작점이다.

## 동작 원리

top-down memoization은 재귀로 문제를 풀되, 이미 계산한 state는 cache에서 반환한다. 구현이 문제 정의와 비슷해 읽기 쉽지만 call stack을 사용한다.

bottom-up tabulation은 작은 state부터 table을 채운다. 재귀 호출이 없고 계산 순서가 명확하지만, state 정의와 반복 순서를 잘못 잡으면 구현이 어색해진다.

DP는 모든 문제에 쓰는 만능 도구가 아니다. 하위 문제가 서로 겹치지 않으면 merge sort 같은 divide and conquer가 더 자연스럽다. 현재 선택만으로 최적성이 보장되면 그리디가 더 단순할 수 있다.

## 백엔드 실무 연결

쿠폰 조합, 포인트 사용, 배송비 구간, 과금 tier 계산처럼 여러 선택을 조합해 최적 비용을 찾아야 하는 문제는 DP 후보가 된다. 예를 들어 예산 한도 안에서 할인 금액을 최대화하는 문제는 knapsack류 state로 볼 수 있다.

문자열 유사도 계산도 DP가 자주 쓰인다. 검색어 오타 보정이나 고객명 fuzzy matching에서 편집 거리(edit distance)를 계산하면 삽입, 삭제, 교체의 최소 비용을 table로 구한다.

다만 실시간 API에서 DP table이 너무 커지면 latency와 memory가 같이 증가한다. state 수, table 크기, cache TTL, 요청당 계산량을 반드시 제한해야 한다.

## 예시

```java
class EditDistance {
    int distance(String a, String b) {
        int[][] dp = new int[a.length() + 1][b.length() + 1];

        for (int i = 0; i <= a.length(); i++) dp[i][0] = i;
        for (int j = 0; j <= b.length(); j++) dp[0][j] = j;

        for (int i = 1; i <= a.length(); i++) {
            for (int j = 1; j <= b.length(); j++) {
                int cost = a.charAt(i - 1) == b.charAt(j - 1) ? 0 : 1;
                dp[i][j] = Math.min(
                        Math.min(dp[i - 1][j] + 1, dp[i][j - 1] + 1),
                        dp[i - 1][j - 1] + cost
                );
            }
        }
        return dp[a.length()][b.length()];
    }
}
```

`dp[i][j]`는 `a`의 앞 i글자와 `b`의 앞 j글자의 편집 거리다. 삭제, 삽입, 교체 중 가장 작은 transition을 선택한다.

## 흔한 실수

- state 정의가 부족해 서로 다른 상황을 같은 table 칸에 저장한다.
- base case를 잘못 채워 첫 행/첫 열부터 틀린다.
- memoization cache key에 필요한 매개변수를 빠뜨린다.
- table 크기를 검토하지 않아 요청 하나가 과도한 메모리를 사용한다.
- 그리디로 충분한 문제에 DP를 적용해 불필요하게 복잡하게 만든다.

## 체크 질문

1. overlapping subproblems가 없으면 DP가 덜 유용한 이유는 무엇인가?
2. memoization과 tabulation은 계산 방향이 어떻게 다른가?
3. `dp[i][j]` 같은 state 정의가 중요한 이유는 무엇인가?
4. 실시간 백엔드 API에서 DP table 크기를 제한해야 하는 이유는 무엇인가?

## 요약

동적 계획법은 반복되는 하위 문제의 답을 저장해 큰 문제를 푸는 전략이다. state, transition, base case를 명확히 잡고 memoization 또는 tabulation으로 구현한다. 백엔드에서는 조합 최적화, 과금/쿠폰 계산, 문자열 유사도에 쓰일 수 있지만, state 수와 메모리 사용량을 통제해야 한다.

## 참고 출처

- [Dynamic programming - Wikipedia](https://en.wikipedia.org/wiki/Dynamic_programming): optimal substructure, overlapping subproblems, top-down/bottom-up 접근을 반영했다.
- [Overlapping subproblems - Wikipedia](https://en.wikipedia.org/wiki/Overlapping_subproblems): 피보나치 예시와 memoization으로 중복 계산을 줄이는 설명을 반영했다.
- [Optimal substructure - Wikipedia](https://en.wikipedia.org/wiki/Optimal_substructure): 하위 문제의 최적해가 전체 최적해를 구성하는 조건을 보강했다.

## 자체 검수

이 유닛은 DP, overlapping subproblems, optimal substructure, memoization, tabulation, state, transition, base case, edit distance처럼 동적 계획법 전용 용어로 작성했다. 예시도 `dp[i][j]` 편집 거리 table이라 그리디나 단순 탐색 유닛에 그대로 붙일 수 없다.
