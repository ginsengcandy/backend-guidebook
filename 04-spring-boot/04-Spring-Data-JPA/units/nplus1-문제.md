# N+1 문제

## 학습 목표

N+1 문제가 root entity 1번 조회 후 연관 데이터 N번 추가 조회로 발생하는 구조를 이해한다. lazy/eager fetch, 반복문 접근, Hibernate SQL 로그, batch fetch size, fetch join, entity graph, DTO query를 사용해 문제를 발견하고 해결하는 방법을 설명할 수 있어야 한다.

## 핵심 개념

N+1 문제는 목록 조회 1번과 각 row의 연관 데이터 조회 N번이 합쳐져 총 N+1개의 SQL이 실행되는 현상이다. 예를 들어 주문 100개를 조회한 뒤 각 주문의 회원 이름을 접근하면 주문 목록 SQL 1개와 회원 조회 SQL 100개가 발생할 수 있다. 핵심은 쿼리 수가 데이터 개수에 비례해 늘어난다는 점이다.

Lazy loading은 N+1을 드러내기 쉽다. association을 실제로 접근할 때 SELECT가 실행되므로 반복문 안에서 lazy field를 접근하면 row마다 쿼리가 나간다. EAGER도 안전하지 않다. JPQL root query가 eager association을 별도 SELECT로 초기화하면 똑같이 추가 쿼리가 여러 번 발생할 수 있다.

해결 방식은 fetch join, batch fetching, entity graph, DTO projection으로 나뉜다. Fetch join은 필요한 association을 한 SQL join으로 가져온다. Batch fetching은 여러 lazy proxy를 일정 크기로 묶어 `where id in (...)` 조회한다. DTO projection은 애초에 필요한 컬럼만 join해서 가져온다.

진단에는 SQL 로그와 쿼리 카운트가 필요하다. Hibernate `org.hibernate.SQL` 로그, p6spy, datasource-proxy, APM의 DB query count를 보면 API 한 번에 몇 개의 SQL이 나갔는지 확인할 수 있다. 단순 응답 시간이 빠른 개발 DB에서는 N+1이 숨고, 운영 데이터가 늘면서 급격히 드러난다.

## 동작 원리

`select o from Order o` JPQL은 기본적으로 `Order` root를 조회한다. `o.customer`가 LAZY proxy라면 customer row는 아직 없다. 코드가 `orders.stream().map(o -> o.getCustomer().getName())`을 실행하면 각 proxy 초기화마다 customer SELECT가 발생한다.

Hibernate의 batch fetching이 켜져 있으면 첫 proxy 초기화 시점에 같은 타입의 미초기화 proxy id들을 모아 IN query로 가져온다. 예를 들어 batch size 50이면 customer 100개를 2번의 추가 SELECT로 줄일 수 있다. fetch join처럼 완전히 1개의 SQL이 되지는 않지만, 컬렉션 페이징 문제를 피하면서 쿼리 수를 크게 줄인다.

컬렉션 fetch join은 row 수를 늘린다. 주문 10개와 각 주문 아이템 5개를 join fetch하면 SQL 결과는 50 row가 되고, Hibernate가 같은 주문 entity를 중복 제거해 조립한다. 이 구조 때문에 컬렉션 fetch join과 pagination을 함께 쓰면 메모리 페이징이나 잘못된 결과가 생길 수 있다.

## 백엔드 실무 연결

주문 목록 API에서 주문 20개를 페이지로 가져온 뒤 각 주문의 고객명, 첫 상품명을 표시한다고 하자. 아무 생각 없이 entity를 반환하면 고객 20번, 아이템 20번의 추가 쿼리가 발생할 수 있다. 목록 화면은 DTO query로 필요한 필드만 조회하고, 상세 화면은 fetch join으로 특정 주문의 그래프를 가져오는 식으로 use case별 조회 전략을 나눈다.

Hibernate User Guide는 batch fetching과 fetching strategy를 통해 association 로딩을 최적화할 수 있다고 설명한다. 이 내용을 적용하면 전역 `hibernate.default_batch_fetch_size` 또는 association별 `@BatchSize`를 두어 lazy loading의 쿼리 수 폭증을 완화할 수 있다.

Vlad Mihalcea는 N+1을 JPA/Hibernate 성능 문제의 대표 사례로 다루며, SQL 로그를 먼저 확인하라고 강조한다. 실무에서도 “JPA가 느리다”가 아니라 특정 endpoint에서 root query와 association access가 어떤 SQL 패턴을 만드는지 보는 것이 출발점이다.

## 예시

```java
@Transactional(readOnly = true)
public List<OrderRow> list() {
    List<Order> orders = orderRepository.findTop20ByOrderByCreatedAtDesc();
    return orders.stream()
            .map(order -> new OrderRow(order.getId(), order.getCustomer().getName()))
            .toList();
}
```

위 코드는 `customer`가 LAZY이면 주문 1번 조회 후 고객 N번 조회가 발생할 수 있다.

```java
@Query("""
    select new com.example.order.OrderRow(o.id, c.name)
    from Order o
    join o.customer c
    order by o.createdAt desc
    """)
List<OrderRow> findOrderRows(Pageable pageable);
```

목록 화면에는 DTO projection으로 필요한 값만 가져오는 방식이 더 예측 가능하다.

## 흔한 실수

1. 개발 DB에서 3건만 보고 N+1을 놓친다.

```java
orders.forEach(order -> log.info("customer={}", order.getCustomer().getName()));
```

데이터가 적으면 쿼리 수 증가가 응답 시간에 잘 드러나지 않는다. 테스트에서 query count를 검증하거나 SQL 로그를 확인한다.

2. 모든 association을 EAGER로 바꾼다.

```java
@ManyToOne(fetch = FetchType.EAGER)
private Customer customer;
```

특정 API의 N+1을 해결하려다 모든 조회의 기본 비용을 높인다. 필요한 쿼리에서 fetch join, entity graph, DTO projection을 선택한다.

3. 컬렉션 fetch join에 pageable을 그대로 붙인다.

```java
@Query("select o from Order o join fetch o.items")
Page<Order> findAllWithItems(Pageable pageable);
```

join 결과 row 기준으로 페이징되거나 메모리에서 페이징될 수 있다. ID 페이지 조회 후 별도 fetch, batch size, DTO 쿼리를 검토한다.

4. 해결 후 SQL 개수를 다시 확인하지 않는다.

쿼리를 바꿨는데 distinct, count query, 추가 lazy 접근 때문에 다른 문제가 생길 수 있다. 변경 전후 query count와 실행 계획을 비교한다.

## 체크 질문

- N+1 문제에서 1과 N은 각각 어떤 쿼리를 의미하는가?
- EAGER fetch가 N+1의 안정적인 해결책이 아닌 이유는 무엇인가?
- batch fetching은 fetch join과 어떤 방식으로 다르게 쿼리 수를 줄이는가?
- 컬렉션 fetch join과 pagination을 함께 사용할 때 위험한 이유는 무엇인가?

## 요약

N+1 문제는 root 목록 조회 후 연관 데이터 조회가 row 수만큼 반복되는 성능 문제다. 해결은 무작정 EAGER로 바꾸는 것이 아니라 SQL 로그로 패턴을 확인하고, fetch join, batch fetching, entity graph, DTO projection 중 use case에 맞는 방법을 고르는 것이다.

## 참고 출처

- https://docs.hibernate.org/orm/current/userguide/html_single/Hibernate_User_Guide.html : fetching strategy, batch fetching, association loading 동작을 반영했다.
- https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html : JPQL `@Query`, projection, pageable query 작성 방식을 예시에 반영했다.
- https://vladmihalcea.com/n-plus-1-query-problem/ : N+1 문제의 SQL 패턴과 진단 관점을 백엔드 실무 연결에 반영했다.

## 자체 검수

이 유닛은 `N+1`, root query, lazy proxy 초기화, batch fetch size, collection fetch join pagination 같은 조회 성능 문제 전용 개념으로 작성했다. 예시와 실수도 반복문 association 접근, EAGER 오남용, pageable fetch join, query count 검증에 집중되어 로딩 전략 일반론과 구별된다.
