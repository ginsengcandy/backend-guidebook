# Repository

## 학습 목표

Spring Data JPA Repository가 인터페이스만으로 CRUD, query method, `@Query`, pagination, projection을 제공하는 방식을 이해한다. `JpaRepository`, `CrudRepository`, repository proxy, derived query, transaction boundary가 실제 백엔드 저장소 계층에서 어떤 책임을 갖는지 설명할 수 있어야 한다.

## 핵심 개념

Repository는 도메인 객체를 저장하고 조회하는 컬렉션 같은 추상화다. Spring Data JPA는 `Repository`, `CrudRepository`, `PagingAndSortingRepository`, `JpaRepository` 계층을 제공하며, 인터페이스를 선언하면 런타임에 프록시 구현체를 만든다. 공식 문서는 repository abstraction이 CRUD method, query method, paging/sorting, custom implementation을 지원한다고 설명한다.

Query method는 메서드 이름을 분석해 JPQL을 만드는 기능이다. `findByEmailAndStatusOrderByCreatedAtDesc` 같은 이름은 property path, keyword, sort clause로 파싱된다. 짧고 명확한 조건에는 유용하지만, 조건이 길어지면 메서드 이름 자체가 쿼리 DSL처럼 변해 유지보수가 어려워진다.

`@Query`는 JPQL 또는 native SQL을 직접 선언한다. JPQL은 entity와 field 이름을 기준으로 쓰고, native SQL은 실제 table과 column 이름을 쓴다. DTO projection, count query, fetch join, database-specific function이 필요할 때 `@Query`를 사용하지만, 동적 조건이 많아지면 Specification, QueryDSL, Criteria를 검토한다.

Repository transaction은 읽기와 쓰기 경계를 가진다. Spring Data JPA의 기본 repository method는 트랜잭션 설정을 갖지만, 서비스 계층에서 여러 repository 호출을 하나의 업무 단위로 묶는 경우 `@Transactional`을 서비스 메서드에 두는 편이 의도가 명확하다.

## 동작 원리

애플리케이션 시작 시 `@EnableJpaRepositories` 또는 Spring Boot auto-configuration이 repository interface를 스캔한다. Spring Data는 각 interface의 domain type과 id type을 읽고, `SimpleJpaRepository` 같은 기본 구현을 target으로 프록시를 만든다. 개발자가 구현 클래스를 작성하지 않아도 `findById`, `save`, `delete`가 동작하는 이유가 여기에 있다.

derived query는 repository factory가 method name을 `PartTree`로 파싱하고 entity metadata와 비교해 쿼리를 구성한다. property 이름이 entity와 맞지 않으면 부팅 시점 또는 호출 시점에 오류가 난다. 이 검증은 문자열 SQL보다 빠르게 문제를 드러내지만, property rename 시 repository method도 함께 바꿔야 한다.

`save`는 새 entity인지 판단해 `EntityManager.persist` 또는 `merge`를 호출한다. Spring Data 문서는 version property나 id property로 new 여부를 판단한다고 설명한다. detached entity에 `save`를 호출하면 merge가 새 managed copy를 반환하므로, 기존 detached 인스턴스가 계속 관리되는 것으로 착각하면 변경이 누락될 수 있다.

## 백엔드 실무 연결

실무에서는 Repository를 “모든 쿼리를 넣는 파일”로 키우기보다 aggregate별 저장소 경계로 유지한다. `OrderRepository`에는 주문 조회와 저장 쿼리를 두고, 통계성 리포트처럼 여러 aggregate를 조합하는 복잡한 읽기는 별도 query repository나 read model로 분리하면 트랜잭션 의도가 선명해진다.

Spring Data 공식 문서는 projection을 통해 entity 전체가 아니라 interface나 DTO로 일부 필드만 조회할 수 있다고 설명한다. 이 내용을 적용하면 관리자 주문 목록 화면에서 `Order`, `OrderItem`, `Payment` 전체 그래프를 로딩하지 않고, 목록에 필요한 주문번호, 상태, 금액, 생성일만 조회해 메모리와 SQL 비용을 줄일 수 있다.

Netflix나 대규모 서비스 기술 글에서 반복적으로 등장하는 원칙은 저장소 계층의 추상화가 장애 분석을 방해하지 않아야 한다는 점이다. Repository method 이름만 보고 실제 SQL을 모르면 인덱스 미사용이나 N+1을 놓치기 쉽기 때문에, 운영에서는 Hibernate SQL 로그, 실행 계획, slow query 로그를 함께 확인한다.

## 예시

```java
public interface OrderRepository extends JpaRepository<Order, Long> {
    Optional<Order> findByOrderNo(String orderNo);

    Page<OrderSummary> findByStatus(OrderStatus status, Pageable pageable);

    @Query("""
        select new com.example.order.OrderSummary(o.id, o.orderNo, o.status, o.totalAmount)
        from Order o
        where o.createdAt >= :from
        order by o.createdAt desc
        """)
    List<OrderSummary> findRecentSummaries(@Param("from") Instant from);
}
```

## 흔한 실수

1. 메서드 이름에 복잡한 업무 조건을 끝없이 넣는다.

```java
List<Order> findByStatusAndPaymentStatusAndCreatedAtBetweenAndCustomerGradeAndDeletedFalseOrderByCreatedAtDesc(...);
```

조건 추가 때마다 이름이 길어지고 count query, fetch 전략, 동적 조건을 제어하기 어렵다. 복잡한 검색은 QueryDSL, Specification, 별도 query repository로 분리한다.

2. `findAll()`로 전체 테이블을 읽는다.

```java
List<Order> orders = orderRepository.findAll();
```

운영 데이터가 수백만 건이면 메모리와 DB 부하가 급증한다. `Pageable`, cursor 조건, stream 처리, batch size를 검토한다.

3. `save`가 항상 managed 인스턴스를 그대로 갱신한다고 착각한다.

```java
Order merged = orderRepository.save(detachedOrder);
detachedOrder.changeMemo("late change");
```

merge는 managed copy를 반환한다. 이후 변경은 반환된 객체에 적용해야 하며, 가능하면 트랜잭션 안에서 조회한 managed entity를 수정한다.

4. native query를 쓰면서 entity 필드 이름을 사용한다.

```java
@Query(value = "select * from Order o where o.createdAt > :from", nativeQuery = true)
List<Order> findNative(@Param("from") Instant from);
```

native SQL은 table/column 이름을 사용한다. 예약어, snake_case 컬럼, schema 이름까지 실제 DB 기준으로 작성해야 한다.

## 체크 질문

- Spring Data JPA가 repository interface만으로 구현체를 제공하는 원리는 무엇인가?
- derived query가 유리한 경우와 불리한 경우는 각각 무엇인가?
- `save`가 내부적으로 `persist`와 `merge` 중 무엇을 호출할지 판단하는 기준은 무엇인가?
- Repository에 모든 조회 요구사항을 몰아넣으면 어떤 유지보수 문제가 생기는가?

## 요약

Repository는 JPA Entity 저장과 조회를 위한 Spring Data의 프록시 기반 추상화다. 단순 CRUD와 명확한 query method에는 강하지만, 복잡한 검색, 대량 조회, fetch 전략, native SQL은 별도 설계와 SQL 검증이 필요하다.

## 참고 출처

- https://docs.spring.io/spring-data/jpa/reference/repositories/core-concepts.html : repository abstraction, CRUD 계층, 인터페이스 기반 구현 생성을 반영했다.
- https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html : derived query, `@Query`, named parameter, native query 사용 방식을 반영했다.
- https://docs.spring.io/spring-data/jpa/reference/jpa/entity-persistence.html : `save`가 persist/merge를 선택하는 방식과 entity new detection을 반영했다.

## 자체 검수

이 유닛은 `JpaRepository`, `derived query`, `@Query`, `repository proxy`, `PartTree`, `persist/merge`처럼 Repository 추상화에만 직접 연결되는 내용을 중심으로 작성했다. 흔한 실수도 긴 query method, `findAll`, merge 반환 객체, native query 컬럼명 문제로 구성되어 Entity나 Fetch Join 문서와 중복되지 않는다.
