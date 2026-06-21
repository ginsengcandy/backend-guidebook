# Fetch Join

## 학습 목표

JPQL fetch join이 association을 조회 결과와 함께 초기화하는 쿼리 레벨 fetch plan이라는 점을 이해한다. `join fetch`, `left join fetch`, 중복 row, `distinct`, pagination 제한, multiple bag fetch 문제가 백엔드 조회 API에 어떤 영향을 주는지 설명할 수 있어야 한다.

## 핵심 개념

Fetch join은 JPQL에서 association을 join하면서 select 결과 entity의 연관 객체까지 초기화하는 문법이다. 일반 join은 조건이나 필터링에 association을 사용할 뿐 lazy association을 반드시 초기화하지 않는다. `join fetch o.customer`는 주문을 조회하면서 customer proxy를 실제 entity로 채우게 만든다.

Inner fetch join과 left fetch join은 일반 SQL join처럼 필수/선택 관계에 따라 다르게 사용한다. `join fetch`는 association이 없는 row를 제외할 수 있고, `left join fetch`는 association이 없어도 root entity를 유지한다. 주문의 optional coupon을 함께 가져올 때는 left join fetch가 자연스럽다.

컬렉션 fetch join은 root row를 중복시킨다. 주문 하나에 아이템 세 개가 있으면 SQL 결과에는 주문 컬럼이 세 번 반복된다. JPQL `distinct`는 Hibernate가 entity 중복 제거를 돕지만, SQL `distinct`와 Java entity de-duplication의 차이를 이해해야 한다.

Fetch join은 pagination과 충돌할 수 있다. 특히 `@OneToMany` 컬렉션을 fetch join한 상태에서 `Pageable`을 적용하면 DB row 기준 limit이 root entity 개수와 맞지 않거나 Hibernate가 메모리에서 페이징할 수 있다. 목록 API에서는 fetch join 대신 ID page 후 추가 조회, batch fetching, DTO query를 검토한다.

## 동작 원리

JPQL parser가 `join fetch`를 만나면 Hibernate는 SQL join을 생성하고 result set의 root entity와 association entity를 함께 hydration한다. root entity는 persistence context의 identity map에 의해 중복 row가 같은 Java 객체로 합쳐진다. association도 initialized 상태가 되어 이후 접근 시 추가 SELECT가 나가지 않는다.

to-one fetch join은 row 수를 늘리지 않으므로 pagination과 비교적 잘 맞는다. 반면 to-many fetch join은 row 수가 자식 개수만큼 늘어난다. limit 20을 SQL에 적용해도 root 주문 20개가 아니라 join row 20개만 가져와 주문 수가 줄어들 수 있다.

여러 bag collection을 동시에 fetch join하면 Hibernate는 `MultipleBagFetchException`을 던질 수 있다. bag은 순서 컬럼이나 set key 없이 중복을 허용하는 list 구조라, 두 bag을 한 result set에서 정확히 조립하기 어렵다. 이때는 fetch join을 분리하거나 Set, order column, batch fetching, DTO query를 고려한다.

## 백엔드 실무 연결

주문 상세 API는 주문 1건, 회원, 배송지처럼 to-one association을 함께 보여주는 경우가 많다. 이때 `join fetch o.customer join fetch o.delivery`는 N+1 없이 필요한 헤더 정보를 한 번에 가져오는 좋은 선택이다. 반면 주문 목록 페이지에서 items 컬렉션까지 fetch join하면 pagination이 흔들리므로 DTO query나 batch fetching이 낫다.

Hibernate 문서는 fetch join이 association을 함께 가져오는 쿼리 전략이지만 pagination과 컬렉션 fetch에 주의해야 한다고 설명한다. 이 내용을 적용하면 repository method 이름에만 의존하지 않고 API별로 fetch plan을 명시적으로 설계하게 된다.

Spring Data JPA에서는 `@Query`로 JPQL fetch join을 작성하거나 `@EntityGraph`로 fetch graph를 지정할 수 있다. 둘 다 N+1 완화에 쓰이지만, fetch join은 쿼리 형태를 직접 통제하고, entity graph는 repository method와 fetch plan을 분리하는 장점이 있다.

## 예시

```java
@Query("""
    select o
    from Order o
    join fetch o.customer
    left join fetch o.coupon
    where o.id = :id
    """)
Optional<Order> findDetail(@Param("id") Long id);
```

```java
@Query("""
    select distinct o
    from Order o
    join fetch o.items
    where o.id in :ids
    """)
List<Order> findAllWithItems(@Param("ids") List<Long> ids);
```

## 흔한 실수

1. 일반 join이 association을 초기화한다고 착각한다.

```java
@Query("select o from Order o join o.customer c where c.grade = :grade")
List<Order> findByCustomerGrade(Grade grade);
```

이 쿼리는 customer 조건을 사용할 뿐 `o.customer`가 반드시 초기화된다는 뜻은 아니다. 함께 가져오려면 `join fetch o.customer`를 사용한다.

2. 컬렉션 fetch join에 `Pageable`을 적용한다.

```java
@Query("select o from Order o join fetch o.items")
Page<Order> findPage(Pageable pageable);
```

root entity 기준 페이징이 깨질 수 있다. 먼저 order id를 page로 구한 뒤, id 목록으로 컬렉션 fetch join을 수행하는 2단계 조회를 고려한다.

3. 여러 List 컬렉션을 동시에 fetch join한다.

```java
@Query("select o from Order o join fetch o.items join fetch o.logs")
List<Order> findWithItemsAndLogs();
```

Hibernate에서 multiple bag fetch 문제가 발생할 수 있다. fetch plan을 나누거나 collection 타입과 매핑을 재검토한다.

4. fetch join 쿼리의 count query를 자동 생성에 맡긴다.

```java
@Query("select o from Order o join fetch o.items where o.status = :status")
Page<Order> findByStatus(OrderStatus status, Pageable pageable);
```

count query에는 fetch join이 맞지 않는다. page가 필요하면 별도 `countQuery`를 명시하거나 fetch 전략을 바꾼다.

## 체크 질문

- 일반 join과 fetch join의 가장 중요한 차이는 무엇인가?
- to-one fetch join과 to-many fetch join이 pagination에서 다르게 동작하는 이유는 무엇인가?
- JPQL `distinct`가 컬렉션 fetch join에서 필요한 경우는 언제인가?
- multiple bag fetch 문제가 생기는 구조는 무엇인가?

## 요약

Fetch join은 JPQL 쿼리에서 필요한 association을 함께 초기화하는 강력한 fetch plan 도구다. 상세 조회와 to-one association에는 효과적이지만, 컬렉션, pagination, 여러 bag association에서는 중복 row와 메모리 페이징을 주의해야 한다.

## 참고 출처

- https://docs.hibernate.org/orm/current/userguide/html_single/Hibernate_User_Guide.html : fetch join, collection fetching, multiple bag fetch, pagination 주의점을 반영했다.
- https://jakarta.ee/specifications/persistence/3.1/jakarta-persistence-spec-3.1 : JPQL join fetch 문법과 association fetching 의미를 반영했다.
- https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html : Spring Data JPA `@Query`, `countQuery`, pageable query 사용 방식을 반영했다.

## 자체 검수

이 유닛은 `join fetch`, `left join fetch`, 중복 row, `distinct`, pagination 제한, multiple bag fetch처럼 Fetch Join에 특화된 내용을 다룬다. 예시와 실수도 일반 join과 fetch join 혼동, 컬렉션 fetch join 페이징, count query 문제에 집중되어 N+1 전체 문서와 별도 주제를 이룬다.
