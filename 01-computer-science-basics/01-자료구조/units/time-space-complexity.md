# 시간복잡도와 공간복잡도

## 학습 목표

- 입력 크기 n에 따라 실행 시간과 메모리 사용량이 어떻게 증가하는지 설명할 수 있다.
- time complexity, space complexity, auxiliary space, worst case, average case, amortized cost를 구분할 수 있다.
- 백엔드 코드의 중첩 루프, N+1 조회, 배치 메모리 사용을 복잡도 관점에서 개선할 수 있다.

## 핵심 개념

시간복잡도는 입력 크기 n이 커질 때 알고리즘의 연산 횟수가 어떻게 증가하는지 나타낸다. 실제 밀리초가 아니라 증가율을 본다. 같은 O(n)이라도 네트워크 호출이 들어가면 실제 시간은 훨씬 클 수 있지만, 입력이 두 배가 될 때 반복 횟수가 어떻게 변하는지는 여전히 중요하다.

공간복잡도는 알고리즘이 사용하는 메모리 양이 입력 크기에 따라 어떻게 증가하는지 나타낸다. 전체 입력을 저장하는 input space와 계산 중 추가로 사용하는 auxiliary space를 구분해야 한다. 예를 들어 이미 받은 `List<User>`는 입력 공간이고, 사용자 ID로 만든 `HashMap<Long, User>`는 보조 공간이다.

최악 시간복잡도(worst case)는 가장 불리한 입력에서의 비용, 평균 시간복잡도(average case)는 입력 분포를 가정한 평균 비용이다. 해시 조회는 평균적으로 빠르지만, 충돌이 몰린 최악의 경우는 다르게 봐야 한다.

amortized cost는 여러 번의 연산을 묶어 평균 비용을 계산한다. `ArrayList.add`가 가끔 resize로 비싸지만 여러 번 추가하면 평균적으로 상수 시간이라는 설명이 여기에 해당한다.

## 동작 원리

복잡도 분석은 코드에서 입력 크기와 함께 반복되는 부분을 찾는 일에서 시작한다. 단일 루프는 보통 O(n), 중첩 루프는 두 입력 크기가 각각 U와 O라면 O(U * O)가 된다. 같은 컬렉션을 두 번 독립적으로 훑으면 O(n + n), 즉 O(n)으로 본다.

공간은 새로 만드는 자료구조를 본다. 정렬된 결과를 새 리스트로 만들면 O(n) 추가 공간이 든다. 스트리밍으로 한 줄씩 처리하면 입력 전체를 들고 있지 않아도 되므로 auxiliary space를 낮출 수 있다.

시간과 공간은 교환 관계가 있다. 주문 목록을 매번 선형 검색하면 추가 메모리는 적지만 느리다. 주문을 `Map<userId, List<Order>>`로 인덱싱하면 메모리는 더 쓰지만 조회 반복을 줄인다.

## 백엔드 실무 연결

N+1 문제는 복잡도 관점으로 보면 "부모 n개마다 자식 조회 1번"이므로 DB round trip이 O(n)번 발생하는 구조다. SQL 한 번의 JOIN이나 `WHERE user_id IN (...)`으로 바꾸면 네트워크 왕복 횟수를 줄일 수 있다.

배치 처리에서는 공간복잡도가 장애로 드러난다. 1천만 행을 모두 `List`에 담으면 heap 사용량이 입력 크기에 비례해 증가한다. chunk 단위로 읽고 처리하면 한 번에 유지하는 객체 수가 chunk size에 제한된다.

API 응답 조립에서도 중첩 루프가 숨어 있다. 사용자 10,000명과 주문 100,000건을 매번 비교하면 10억 번 비교가 된다. 주문을 userId별 map으로 먼저 묶으면 목록을 한 번씩만 훑는다.

## 예시

```java
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

record User(long id, String name) {}
record Order(long userId, long orderId) {}
record UserOrders(User user, List<Order> orders) {}

class OrderAssembler {
    List<UserOrders> slow(List<User> users, List<Order> orders) {
        List<UserOrders> result = new ArrayList<>();
        for (User user : users) {
            List<Order> owned = new ArrayList<>();
            for (Order order : orders) {
                if (order.userId() == user.id()) {
                    owned.add(order);
                }
            }
            result.add(new UserOrders(user, owned));
        }
        return result;
    }

    List<UserOrders> faster(List<User> users, List<Order> orders) {
        Map<Long, List<Order>> byUserId = new HashMap<>();
        for (Order order : orders) {
            byUserId.computeIfAbsent(order.userId(), k -> new ArrayList<>()).add(order);
        }

        List<UserOrders> result = new ArrayList<>();
        for (User user : users) {
            result.add(new UserOrders(user, byUserId.getOrDefault(user.id(), List.of())));
        }
        return result;
    }
}
```

`slow`는 사용자 수 U와 주문 수 O를 곱한 O(U * O) 비교를 수행한다. `faster`는 주문을 한 번, 사용자를 한 번 훑으므로 O(U + O) 시간에 가깝지만, `byUserId` map 때문에 O(O) 추가 공간을 사용한다.

## 흔한 실수

- DB 호출, Redis 호출, HTTP 호출을 단순 CPU 반복처럼 취급한다. Big-O와 별개로 round trip 횟수는 지연 시간에 크게 반영된다.
- 입력 크기를 하나의 n으로만 둔다. 사용자 수 U, 주문 수 O처럼 서로 다른 입력은 곱인지 합인지 구분해야 한다.
- 공간복잡도를 무시하고 map을 무제한으로 만든다. 시간은 빨라져도 heap pressure와 GC pause가 증가할 수 있다.
- 최악 사례를 확인하지 않는다. 특정 고객 한 명에게 주문이 몰리는 skewed data에서 평균 가정이 깨질 수 있다.

## 체크 질문

1. O(U * O) 코드를 O(U + O)로 바꿀 때 어떤 추가 공간이 생기는가?
2. auxiliary space와 input space는 어떻게 다른가?
3. N+1 조회는 시간복잡도보다 어떤 실무 비용이 더 크게 드러나는가?
4. amortized cost가 `ArrayList.add` 설명에 필요한 이유는 무엇인가?

## 요약

시간복잡도는 입력이 커질 때 연산이 늘어나는 방식이고, 공간복잡도는 메모리 사용량이 늘어나는 방식이다. 백엔드에서는 CPU 반복뿐 아니라 DB round trip, 네트워크 호출, heap 사용량, GC 비용과 함께 해석해야 한다. Map 인덱싱처럼 시간을 줄이는 선택은 보조 공간을 늘릴 수 있으므로, 데이터 크기와 서비스 한계를 함께 봐야 한다.

## 참고 출처

- [Time complexity - Wikipedia](https://en.wikipedia.org/wiki/Time_complexity): 입력 크기에 대한 실행 시간 증가율과 점근적 분석 관점을 반영했다.
- [Space complexity - Wikipedia](https://en.wikipedia.org/wiki/Space_complexity): input space와 auxiliary space를 구분하는 설명을 반영했다.
- [Oracle Java 21 ArrayList](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ArrayList.html): `ArrayList.add`의 amortized constant time 설명을 amortized cost 예시에 반영했다.

## 자체 검수

이 유닛은 time complexity, space complexity, input space, auxiliary space, worst case, average case, amortized cost, round trip, GC pressure처럼 복잡도 분석 전용 용어로 구성했다. 예시도 중첩 루프를 `HashMap` 인덱스로 바꾸며 시간과 공간의 교환을 보여주므로 특정 자료구조 소개 문서와 구별된다.
