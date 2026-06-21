# Big-O 표기법

## 학습 목표

- Big-O가 입력 크기에 따른 성장률의 상한을 표현한다는 점을 설명할 수 있다.
- O(1), O(log n), O(n), O(n log n), O(n^2), O(2^n)의 차이를 예시로 구분할 수 있다.
- O, Omega, Theta의 의미 차이를 코드 리뷰에서 혼동하지 않는다.

## 핵심 개념

Big-O는 함수가 충분히 큰 입력에서 어떤 기준 함수보다 빠르게 커지지 않는다는 상한(upper bound)을 표현한다. 컴퓨터 과학에서는 알고리즘의 실행 시간이나 메모리 요구량이 입력 크기 n에 따라 어떻게 증가하는지 분류할 때 사용한다.

상수 계수와 낮은 차수 항은 보통 제거한다. `3n + 20`은 O(n), `2n^2 + 100n`은 O(n^2)로 쓴다. 입력이 매우 커질 때 가장 빠르게 커지는 항이 지배하기 때문이다.

로그 밑도 Big-O에서는 보통 중요하지 않다. `log2(n)`과 `log10(n)`은 상수 배 차이이므로 둘 다 O(log n)으로 본다. Wikipedia Big O 문서의 "로그 밑 차이는 상수 계수로 흡수된다"는 설명을 이 부분에 반영했다.

O는 상한, Omega는 하한, Theta는 상한과 하한이 같은 tight bound를 의미한다. "이 알고리즘은 O(n)"이라는 말은 n보다 빨리 커지지 않는 상한을 말할 뿐, 항상 정확히 n번 돈다는 뜻은 아니다.

## 동작 원리

O(1)은 입력 크기와 무관하게 일정한 횟수로 끝나는 연산이다. 배열 인덱스 접근이나 `HashMap`의 평균 조회가 여기에 가깝다.

O(log n)은 입력을 절반씩 줄이는 구조에서 자주 나온다. 정렬된 배열의 이분 탐색은 한 번 비교할 때마다 남은 후보가 절반으로 줄어든다.

O(n)은 입력을 한 번 훑는 경우다. 전체 사용자 목록에서 비활성 사용자를 세는 루프가 그렇다. O(n log n)은 비교 기반 정렬에서 자주 등장한다. O(n^2)은 모든 쌍을 비교하는 중첩 루프에서 나온다. O(2^n)은 각 원소를 선택하거나 선택하지 않는 모든 부분집합 탐색처럼 입력 하나가 늘 때 경우의 수가 두 배가 되는 구조다.

## 백엔드 실무 연결

코드 리뷰에서 "이 API는 O(n^2)입니다"라고 말할 때는 단순히 느리다는 감상이 아니라 입력 목록이 커질수록 비교 횟수가 제곱으로 증가한다는 구체적인 주장이어야 한다. 사용자 수가 1,000에서 10,000으로 늘면 10배가 아니라 100배의 비교가 될 수 있다.

다만 Big-O는 DB 인덱스, 네트워크 지연, lock 대기, serialization 비용을 모두 설명하지 않는다. O(log n)인 DB index scan도 디스크 I/O나 캐시 hit ratio에 따라 실제 시간은 달라진다. 그래서 백엔드에서는 Big-O로 증가율을 보고, 메트릭으로 실제 병목을 확인한다.

SLA가 있는 API에서는 "현재 100건에서는 괜찮다"보다 "10,000건에서 성장률이 어떻게 되는가"가 더 중요하다. Big-O는 작은 입력의 체감 성능이 아니라 데이터가 커질 때 위험해지는 코드를 찾는 도구다.

## 예시

```java
boolean containsLinear(List<Long> ids, long target) {
    for (long id : ids) {
        if (id == target) return true;
    }
    return false;
}

boolean containsBinary(List<Long> sortedIds, long target) {
    int left = 0;
    int right = sortedIds.size() - 1;
    while (left <= right) {
        int mid = left + (right - left) / 2;
        long value = sortedIds.get(mid);
        if (value == target) return true;
        if (value < target) left = mid + 1;
        else right = mid - 1;
    }
    return false;
}
```

| 코드 | 조건 | Big-O |
| --- | --- | --- |
| `containsLinear` | 정렬 필요 없음, 앞에서부터 확인 | O(n) |
| `containsBinary` | 정렬된 리스트 필요, 절반씩 제거 | O(log n) |
| 모든 사용자와 모든 주문 비교 | 두 목록의 모든 쌍 확인 | O(U * O) |
| `HashMap.get` | 충돌이 잘 분산된 평균 상황 | 평균 O(1) |

## 흔한 실수

- Big-O를 실제 실행 시간으로 읽는다. O(n) 코드가 O(log n) 코드보다 항상 빠르거나 느린 것은 아니다.
- O(n)을 "정확히 n번"으로 해석한다. Big-O는 상한 표기이며 상수 계수와 낮은 차수 항을 숨긴다.
- 정렬 비용을 빼고 이분 탐색만 비교한다. 한 번만 찾는다면 정렬 O(n log n)이 더 클 수 있다.
- 평균 O(1)을 최악 O(1)로 말한다. 해시 충돌, lock, resize 같은 조건을 함께 봐야 한다.
- 입력 크기를 잘못 잡는다. 문자열 처리에서는 문자 수, 그래프 탐색에서는 정점 V와 간선 E가 입력 크기다.

## 체크 질문

1. `2n^2 + 10n + 3`을 Big-O로 쓰면 무엇이고, 왜 그런가?
2. O(log n) 알고리즘은 보통 입력을 어떤 방식으로 줄이는가?
3. O, Omega, Theta는 각각 어떤 종류의 경계를 의미하는가?
4. Big-O만으로 API latency를 완전히 설명할 수 없는 이유는 무엇인가?

## 요약

Big-O는 입력 크기가 커질 때 실행 시간이나 메모리 사용량의 성장률을 표현하는 상한 표기다. 상수 계수와 낮은 차수 항은 제거하고, 가장 지배적인 성장 항을 본다. 백엔드에서는 중첩 루프, 정렬, 탐색, 해시 조회, 그래프 탐색의 확장 위험을 설명하는 언어로 쓰되, 실제 지연 시간은 DB, 네트워크, I/O, lock 메트릭과 함께 확인해야 한다.

## 참고 출처

- [Big O notation - Wikipedia](https://en.wikipedia.org/wiki/Big_O_notation): Big-O가 성장률의 상한을 나타내고 상수 계수 및 로그 밑 차이를 무시한다는 설명을 반영했다.
- [Time complexity - Wikipedia](https://en.wikipedia.org/wiki/Time_complexity): 시간복잡도가 입력 크기에 대한 함수로 표현되며 보통 Big-O로 나타난다는 설명을 반영했다.
- [NIST Dictionary of Algorithms and Data Structures - big-O notation](https://xlinux.nist.gov/dads/HTML/bigOnotation.html): 알고리즘과 자료구조 용어로서 Big-O의 정의를 확인하는 출처로 반영했다.

## 자체 검수

이 유닛은 upper bound, O(1), O(log n), O(n), O(n log n), O(n^2), Omega, Theta, 지배항처럼 Big-O 표기 자체를 설명하는 용어로 구성했다. 예시도 선형 탐색과 이분 탐색의 성장률 비교라서 특정 자료구조 내부 구현 설명과 구별된다.
