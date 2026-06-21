# 이분 탐색

## 학습 목표

- 정렬된 데이터에서 left, right, mid를 갱신하며 탐색하는 과정을 설명할 수 있다.
- lower bound, upper bound, insertion point, off-by-one 오류를 구분할 수 있다.
- 백엔드에서 시간 구간, ID 범위, 정렬된 이벤트 목록의 경계를 찾는 데 이분 탐색을 적용할 수 있다.

## 핵심 개념

이분 탐색(binary search)은 정렬된 배열이나 리스트에서 탐색 범위를 절반씩 줄인다. 매 단계에서 중간값 mid를 target과 비교하고, target이 더 작으면 오른쪽 절반을 버리고, 더 크면 왼쪽 절반을 버린다.

사전 조건은 정렬이다. 정렬되지 않은 데이터에 이분 탐색을 적용하면 결과가 우연히 맞거나 틀릴 수 있다. Oracle `Arrays.binarySearch` 문서는 지정 배열에서 binary search algorithm으로 값을 찾는 메서드를 제공한다. 이 문서의 존재 자체가 Java 표준 라이브러리에서도 이분 탐색을 "정렬 배열 탐색" API로 다룬다는 점을 보여준다.

lower bound는 target 이상이 처음 나타나는 위치, upper bound는 target보다 큰 값이 처음 나타나는 위치다. 값의 존재 여부만 확인하는 이분 탐색보다 경계 탐색이 실무에서 더 자주 필요하다.

## 동작 원리

닫힌 구간 `[left, right]` 방식에서는 `left <= right` 동안 반복한다. `mid = left + (right - left) / 2`로 계산하면 `left + right` overflow를 피할 수 있다.

lower bound 방식에서는 반열린 구간 `[left, right)`을 많이 쓴다. `mid` 값이 target 이상이면 답 후보가 mid 왼쪽에도 있을 수 있으므로 `right = mid`로 줄인다. target보다 작으면 `left = mid + 1`로 줄인다. 반복이 끝나면 `left`가 삽입 위치다.

Oracle `Collections.binarySearch`는 검색 실패 시 insertion point 정보를 음수로 인코딩해 반환한다. 이 내용은 "찾지 못했을 때도 경계 위치가 의미 있다"는 설명에 반영했다.

## 백엔드 실무 연결

정렬된 이벤트 타임라인에서 특정 시각 이후 첫 이벤트를 찾을 때 lower bound가 쓰인다. 로그가 `createdAt` 순서로 정렬되어 있다면 전체를 훑지 않고 경계를 찾을 수 있다.

커서 기반 페이지네이션에서도 경계 사고가 중요하다. `id < lastSeenId`나 `(createdAt, id) < (?, ?)` 조건은 다음 페이지의 시작 경계를 찾는 문제다. DB가 인덱스로 이 경계를 찾으면 애플리케이션 이분 탐색과 같은 절반 줄이기는 아니지만, 정렬된 key space에서 경계를 찾는다는 점이 닮았다.

배치 재처리에서는 실패한 offset 이후 첫 메시지, 특정 sequence 이상 첫 record를 찾아 재시작할 수 있다. 이때 "같은 값이 여러 개 있을 수 있음"을 고려해 lower bound를 써야 한다.

## 예시

```java
import java.time.Instant;
import java.util.List;

record Event(long id, Instant createdAt) {}

class EventSearch {
    int firstAtOrAfter(List<Event> events, Instant target) {
        int left = 0;
        int right = events.size();

        while (left < right) {
            int mid = left + (right - left) / 2;
            if (!events.get(mid).createdAt().isBefore(target)) {
                right = mid;
            } else {
                left = mid + 1;
            }
        }
        return left;
    }
}
```

이 코드는 target 시각 이상인 첫 이벤트 인덱스를 찾는다. 같은 시각 이벤트가 여러 개 있어도 첫 경계를 반환한다.

## 흔한 실수

- 정렬되지 않은 목록에 이분 탐색을 사용한다.
- `mid = (left + right) / 2`로 overflow 가능성을 만든다.
- `left`, `right` 갱신에서 `mid`를 그대로 유지해 무한 루프를 만든다.
- 존재 여부 탐색과 lower bound 탐색을 섞어 중복 값 처리에 실패한다.
- `Collections.binarySearch`의 음수 반환값을 insertion point로 복원하지 않고 그대로 인덱스로 쓴다.

## 체크 질문

1. 이분 탐색의 가장 중요한 사전 조건은 무엇인가?
2. lower bound와 upper bound는 각각 어떤 위치를 의미하는가?
3. `left + (right - left) / 2`를 쓰는 이유는 무엇인가?
4. 같은 timestamp 이벤트가 여러 개 있을 때 단순 존재 탐색보다 lower bound가 필요한 이유는 무엇인가?

## 요약

이분 탐색은 정렬된 데이터에서 범위를 절반씩 줄이는 알고리즘이다. 단순 값 탐색뿐 아니라 lower bound, upper bound, insertion point를 찾는 데 중요하다. 백엔드에서는 시간순 이벤트, sequence, cursor pagination, 재처리 offset처럼 정렬된 경계를 찾는 문제에 자주 연결된다.

## 참고 출처

- [Oracle Java 21 Arrays](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Arrays.html): `binarySearch`가 Java 배열에서 이분 탐색 API로 제공되는 점을 반영했다.
- [Oracle Java 21 Collections](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Collections.html): `binarySearch`의 insertion point 반환 규칙을 경계 탐색 설명에 반영했다.
- [Binary search algorithm - Wikipedia](https://en.wikipedia.org/wiki/Binary_search_algorithm): 정렬 배열에서 중간값 비교로 탐색 범위를 절반씩 줄이는 알고리즘 설명을 보강했다.

## 자체 검수

이 유닛은 left, right, mid, lower bound, upper bound, insertion point, off-by-one, 정렬 사전 조건처럼 이분 탐색 전용 개념으로 구성했다. 예시도 timestamp 경계 인덱스를 찾는 코드라서 일반 탐색 유닛에 붙이면 경계 탐색의 핵심이 흐려진다.
