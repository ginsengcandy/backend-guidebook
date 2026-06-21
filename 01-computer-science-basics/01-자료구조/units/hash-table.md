# 해시 테이블

## 학습 목표

- 해시 함수, 버킷, 충돌, 체이닝, 오픈 어드레싱의 관계를 설명할 수 있다.
- `HashMap`의 load factor, capacity, rehash가 성능에 미치는 영향을 이해한다.
- Java의 `equals`/`hashCode` 계약이 백엔드 조회 로직에 왜 중요한지 설명할 수 있다.

## 핵심 개념

해시 테이블은 key를 해시 함수에 넣어 해시 코드를 만들고, 이 값을 버킷 배열의 인덱스로 바꿔 value를 저장한다. 이상적으로는 서로 다른 key가 서로 다른 버킷에 흩어져 `get`, `put`, `remove`가 평균 O(1)에 가깝게 동작한다.

충돌은 서로 다른 key가 같은 버킷에 매핑되는 상황이다. 충돌 처리는 크게 체이닝(separate chaining)과 오픈 어드레싱(open addressing)으로 나뉜다. 체이닝은 같은 버킷에 여러 엔트리를 리스트나 트리 형태로 연결한다. 오픈 어드레싱은 같은 배열 안에서 다음 후보 칸을 probing해 빈 위치를 찾는다.

Oracle `HashMap` 문서는 기본 연산이 해시 함수가 원소를 버킷에 잘 분산시킨다는 가정 아래 상수 시간 성능을 제공한다고 설명한다. 또한 capacity는 버킷 수, load factor는 테이블이 얼마나 찼을 때 확장할지 정하는 값이며, 기본 load factor 0.75가 시간과 공간 사이의 일반적인 균형이라고 설명한다. 이 내용은 평균 시간복잡도와 rehash 설명에 반영했다.

## 동작 원리

`put(key, value)`는 먼저 `key.hashCode()`를 기반으로 버킷 인덱스를 계산한다. 해당 버킷이 비어 있으면 엔트리를 넣고, 이미 엔트리가 있으면 `equals`로 같은 key인지 비교한다. 같은 key라면 value를 교체하고, 다른 key라면 충돌 처리 구조 안에 새 엔트리를 추가한다.

`get(key)`도 같은 해시 계산으로 버킷을 찾는다. 버킷 안에 후보가 여러 개 있으면 `equals`로 정확한 key를 찾는다. 그래서 `hashCode`가 같아도 `equals`가 다르면 다른 key이고, `equals`가 true인 객체는 반드시 같은 `hashCode`를 가져야 한다.

엔트리 수가 `capacity * loadFactor`를 넘으면 `HashMap`은 더 큰 버킷 배열을 만들고 rehash한다. 이 순간은 비용이 크지만, 미리 충분한 initial capacity를 주면 대량 삽입 중 rehash 횟수를 줄일 수 있다.

최악의 경우 모든 key가 같은 버킷에 몰리면 탐색은 버킷 내부 구조를 훑어야 한다. Oracle 문서는 같은 `hashCode()`를 가진 key가 많으면 해시 테이블 성능이 느려질 수 있고, key가 `Comparable`이면 tie-break에 비교 순서를 활용할 수 있다고 설명한다. 이 점은 "평균 O(1)"을 "항상 O(1)"로 오해하지 않도록 반영했다.

## 백엔드 실무 연결

`HashMap`은 요청 단위 임시 인덱스에 자주 쓰인다. 예를 들어 주문 목록을 `userId`별로 묶어 N+1 조회 결과를 합치거나, idempotency key를 저장해 같은 결제 요청을 중복 처리하지 않도록 막을 수 있다.

캐시 key 객체를 직접 만들 때 `equals`와 `hashCode`를 잘못 구현하면 장애가 난다. DB에서는 같은 사용자 ID인데 Java key 객체는 서로 다른 bucket에 들어가거나, 조회 시 같은 key로 인식되지 않아 캐시 miss가 반복될 수 있다.

동시성도 중요하다. Oracle 문서는 `HashMap`이 synchronized 되지 않으며 여러 스레드가 동시에 구조적 변경을 하면 외부 동기화가 필요하다고 설명한다. 웹 서버의 공유 상태에 `HashMap`을 그대로 두고 여러 요청 스레드가 수정한다면 `ConcurrentHashMap`이나 명확한 lock 정책을 검토해야 한다.

## 예시

```java
import java.util.HashMap;
import java.util.Map;

final class UserKey {
    private final long tenantId;
    private final long userId;

    UserKey(long tenantId, long userId) {
        this.tenantId = tenantId;
        this.userId = userId;
    }

    @Override
    public boolean equals(Object o) {
        if (!(o instanceof UserKey other)) return false;
        return tenantId == other.tenantId && userId == other.userId;
    }

    @Override
    public int hashCode() {
        return Long.hashCode(tenantId) * 31 + Long.hashCode(userId);
    }
}

class UserCache {
    private final Map<UserKey, String> names = new HashMap<>(1024);

    String findName(long tenantId, long userId) {
        return names.get(new UserKey(tenantId, userId));
    }
}
```

`equals`만 있고 `hashCode`가 없으면 같은 논리 key가 다른 버킷 후보가 되어 조회가 실패할 수 있다. `tenantId`를 빼고 `userId`만 key로 삼으면 멀티테넌트 환경에서 다른 고객사의 사용자를 같은 사용자로 취급하는 더 위험한 버그가 된다.

## 흔한 실수

- 평균 O(1)을 보장 시간으로 착각한다. 충돌이 몰리면 버킷 내부 탐색 비용이 커진다.
- key 객체의 mutable field를 `hashCode`에 사용한다. 삽입 뒤 필드가 바뀌면 원래 버킷에서 찾을 수 없다.
- `HashMap` iteration 순서에 의존한다. Oracle 문서는 `HashMap`이 순서를 보장하지 않는다고 명시한다.
- 대량 삽입 전에 initial capacity를 고려하지 않는다. rehash가 반복되어 짧은 배치에서도 CPU가 튈 수 있다.
- 공유 `HashMap`을 여러 요청 스레드가 동시에 수정한다. 구조적 변경에는 외부 동기화가 필요하다.

## 체크 질문

1. 해시 함수가 key를 버킷 인덱스로 바꾸는 과정에서 충돌은 왜 피할 수 없는가?
2. 체이닝과 오픈 어드레싱은 충돌을 각각 어떻게 처리하는가?
3. `equals`가 true인 두 객체의 `hashCode`가 다르면 `HashMap` 조회에 어떤 문제가 생기는가?
4. load factor가 너무 높으면 시간과 공간 중 무엇이 절약되고 무엇이 나빠지는가?

## 요약

해시 테이블은 해시 함수로 key를 버킷에 분산시켜 평균적으로 빠른 조회를 제공한다. 충돌은 체이닝이나 오픈 어드레싱으로 처리하며, 충돌이 많으면 최악 성능은 나빠진다. Java `HashMap`에서는 capacity, load factor, rehash, `equals`/`hashCode`, 동시 수정 여부가 실무 성능과 정확성에 직접 연결된다.

## 참고 출처

- [Oracle Java 21 HashMap](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/HashMap.html): `HashMap`의 bucket, capacity, load factor, rehash, 평균 상수 시간, 순서 미보장, 비동기화 특성을 본문에 반영했다.
- [Open Data Structures - Hash Tables](https://opendatastructures.org/ods-java/5_Hash_Tables.html): 해시 테이블의 충돌 처리와 해시 기반 저장 모델을 설명하는 데 참고했다.
- [Hash table - Wikipedia](https://en.wikipedia.org/wiki/Hash_table): separate chaining과 open addressing의 차이를 보강하는 데 참고했다.

## 자체 검수

이 유닛은 해시 함수, 버킷, 충돌, 체이닝, 오픈 어드레싱, load factor, rehash, `equals/hashCode`처럼 해시 테이블 고유 용어를 중심으로 전개했다. 예시도 `HashMap` key 객체의 동등성 계약과 멀티테넌트 캐시 문제를 다루므로 배열, 트리, 그래프 유닛에 그대로 옮길 수 없다.
