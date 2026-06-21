# 탐색

## 학습 목표

- 선형 탐색, 해시 탐색, 트리 탐색, 조건 탐색의 차이를 설명할 수 있다.
- 탐색 대상의 정렬 여부와 인덱스 유무가 알고리즘 선택에 미치는 영향을 이해한다.
- 백엔드에서 리스트 스캔을 `HashMap`, `TreeMap`, DB 인덱스로 바꾸는 판단을 할 수 있다.

## 핵심 개념

탐색은 데이터 집합에서 원하는 원소나 조건을 만족하는 원소를 찾는 과정이다. 선형 탐색(linear search)은 처음부터 끝까지 확인한다. 정렬도 인덱스도 필요 없지만 O(n) 시간이 든다.

해시 탐색은 key를 해시 함수로 bucket에 매핑해 평균 O(1)에 가깝게 찾는다. Java `HashMap` 문서는 해시 함수가 원소를 버킷에 잘 분산한다는 가정 아래 `get`과 `put`이 상수 시간 성능을 제공한다고 설명한다. 이 내용은 "탐색 전에 key-value 인덱스를 만들면 반복 검색을 줄일 수 있다"는 설명에 반영했다.

트리 탐색은 정렬된 key 구조를 따라 비교하며 내려간다. 균형 트리에서는 O(log n)에 가깝고, 범위 탐색도 자연스럽다. 단순히 존재 여부만 찾는지, 가장 작은 값/큰 값/범위를 찾는지에 따라 자료구조가 달라진다.

## 동작 원리

선형 탐색은 각 원소를 하나씩 비교한다. 조건이 복잡하거나 한 번만 찾는 작은 목록에는 충분히 실용적이다.

해시 기반 탐색은 먼저 key로 map을 만든다. 같은 데이터를 여러 번 찾는다면 전처리 O(n)을 지불하고 이후 조회를 평균 O(1)로 낮춘다.

트리 기반 탐색은 key 비교 결과에 따라 왼쪽 또는 오른쪽으로 이동한다. 정렬 순서를 유지하므로 `floor`, `ceiling`, `subMap` 같은 근접/범위 탐색에 강하다.

Oracle `Arrays` 문서에는 `binarySearch`가 정렬된 배열에서 값을 찾는 메서드로 제공된다. 이는 탐색 알고리즘이 데이터의 사전 조건, 특히 정렬 여부에 의존한다는 점을 보여주는 출처로 반영했다.

## 백엔드 실무 연결

주문 목록 100,000개에서 사용자별 주문을 매번 선형 탐색하면 API 조립 시간이 급격히 늘어난다. 요청 한 번 안에서 `Map<Long, List<Order>>`를 만들면 사용자별 주문 조회가 빨라진다.

DB에서도 탐색은 인덱스와 연결된다. `WHERE email = ?`가 자주 실행되면 email 인덱스가 없을 때 테이블 스캔이 발생할 수 있다. 애플리케이션의 선형 탐색과 DB의 full scan은 위치만 다를 뿐 "모두 훑는다"는 점에서 같은 냄새가 난다.

캐시 조회에서는 key 설계가 탐색 성능을 좌우한다. `tenantId:userId`처럼 충돌과 중복 의미를 줄이는 key를 쓰면 잘못된 hit와 miss를 줄일 수 있다.

## 예시

```java
import java.util.HashMap;
import java.util.List;
import java.util.Map;

record Product(long id, String name) {}

class ProductLookup {
    Product linearFind(List<Product> products, long id) {
        for (Product product : products) {
            if (product.id() == id) {
                return product;
            }
        }
        return null;
    }

    Map<Long, Product> indexById(List<Product> products) {
        Map<Long, Product> index = new HashMap<>();
        for (Product product : products) {
            index.put(product.id(), product);
        }
        return index;
    }
}
```

한 번 찾고 끝나면 `linearFind`도 충분하다. 같은 요청에서 상품 ID를 수백 번 매칭해야 한다면 `indexById`가 전처리 비용을 감수할 가치가 있다.

## 흔한 실수

- 작은 테스트 데이터에서 선형 탐색이 빨라 보여 대량 데이터 경로에도 그대로 둔다.
- map 인덱스를 만들면서 key 중복 정책을 정하지 않는다. 마지막 값으로 덮을지, 리스트로 모을지 결정해야 한다.
- 정렬되지 않은 목록에 이분 탐색을 적용한다.
- DB에서 가져온 후 Java에서 찾으면 된다고 생각해 인덱스 없는 대량 조회를 방치한다.
- 탐색 실패를 `null`로만 표현해 실제 null 값과 미존재를 혼동한다.

## 체크 질문

1. 한 번만 찾는 경우와 반복해서 찾는 경우 탐색 전략은 어떻게 달라지는가?
2. 해시 탐색의 평균 O(1)이 성립하려면 어떤 조건이 필요한가?
3. 범위 탐색에는 왜 단순 `HashMap`보다 정렬 구조가 더 어울리는가?
4. DB full scan과 애플리케이션 선형 탐색은 어떤 점에서 닮았는가?

## 요약

탐색은 원하는 원소를 찾는 작업이며 선형, 해시, 트리, 이분 탐색처럼 여러 형태가 있다. 데이터가 정렬되어 있는지, key가 있는지, 한 번 찾는지 반복해서 찾는지에 따라 선택이 달라진다. 백엔드에서는 리스트 스캔, map 인덱싱, DB 인덱스, 캐시 key 설계가 모두 탐색 문제로 이어진다.

## 참고 출처

- [Oracle Java 21 HashMap](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/HashMap.html): 해시 기반 평균 상수 시간 조회와 bucket 분산 조건을 반영했다.
- [Oracle Java 21 Arrays](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Arrays.html): `binarySearch`가 정렬 배열 탐색 API로 제공되는 점을 탐색 사전 조건 설명에 반영했다.
- [Open Data Structures](https://opendatastructures.org/ods-java/): 리스트, 해시 테이블, 트리 기반 구조별 탐색 비용을 비교하는 배경으로 참고했다.

## 자체 검수

이 유닛은 linear search, hash lookup, tree search, range search, full scan, index, key-value lookup처럼 탐색 전용 관점으로 작성했다. 예시는 상품 ID 조회와 요청 단위 인덱스 생성이라 정렬이나 DP 유닛에 그대로 붙이면 핵심이 맞지 않는다.
