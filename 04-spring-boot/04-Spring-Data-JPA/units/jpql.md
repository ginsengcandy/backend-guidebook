# JPQL

## 학습 목표

JPQL이 테이블이 아니라 Entity와 필드를 대상으로 하는 객체 지향 쿼리 언어라는 점을 이해한다. select, join, path expression, parameter binding, constructor expression, bulk update/delete, fetch join, function 사용이 SQL 생성과 영속성 컨텍스트에 어떤 영향을 주는지 설명할 수 있어야 한다.

## 핵심 개념

JPQL(Java Persistence Query Language)은 JPA 표준 쿼리 언어다. SQL이 table과 column을 대상으로 한다면 JPQL은 entity name과 persistent field를 대상으로 한다. `select o from Order o where o.status = :status`에서 `Order`는 테이블 이름이 아니라 entity 이름이고, `status`는 컬럼명이 아니라 entity 필드다.

Path expression은 연관관계와 embedded field를 탐색하는 문법이다. `o.customer.name`처럼 to-one association은 경로 탐색이 가능하지만, collection-valued association은 직접 더 깊게 탐색할 수 없어 join이 필요하다. 이 규칙을 모르면 JPQL이 암묵적 join을 만들거나 예외를 던지는 이유를 이해하기 어렵다.

Parameter binding은 쿼리 값 주입 방식이다. named parameter `:status`와 positional parameter `?1`이 있지만, 실무에서는 가독성과 리팩터링 안정성 때문에 named parameter를 선호한다. 문자열 연결로 값을 붙이면 JPQL injection과 타입 변환 오류 위험이 커진다.

Constructor expression은 DTO를 바로 생성하는 문법이다. `select new com.example.OrderRow(o.id, o.status)`처럼 fully qualified class name과 생성자 인자를 맞춰야 한다. Entity 전체를 로딩하지 않고 목록 화면에 필요한 필드만 가져올 수 있어 읽기 API 최적화에 자주 쓰인다.

## 동작 원리

JPA provider는 JPQL을 파싱해 entity metadata 기준으로 SQL AST를 만들고, dialect에 맞는 SQL을 생성한다. 필드 이름은 매핑 정보를 통해 column 이름으로 바뀌고, association join은 foreign key 조건으로 변환된다. 그래서 JPQL은 DB 독립성을 일부 제공하지만, 모든 DB function과 optimizer 차이를 숨기지는 못한다.

JPQL query 실행 전에는 flush mode에 따라 영속성 컨텍스트가 flush될 수 있다. 같은 트랜잭션에서 entity를 변경한 뒤 JPQL select를 실행하면, 쿼리 결과와 DB 상태의 일관성을 맞추기 위해 update SQL이 먼저 나갈 수 있다. SQL 로그에서 select 전에 update가 보이는 이유가 여기에 있다.

Bulk update/delete JPQL은 영속성 컨텍스트를 거치지 않고 DB에 직접 실행된다. 이미 managed 상태인 entity는 bulk 결과를 모를 수 있다. 따라서 bulk 연산 후에는 persistence context를 clear하거나, Spring Data JPA의 `@Modifying(clearAutomatically = true)`를 검토한다.

## 백엔드 실무 연결

검색 API에서는 조건이 고정된 단순 조회에 JPQL이 적합하다. 예를 들어 특정 기간의 결제 완료 주문 목록을 DTO로 조회할 때 JPQL constructor expression을 쓰면 entity graph를 모두 로딩하지 않고 필요한 컬럼만 가져올 수 있다. 반면 조건 조합이 많고 정렬/필터가 동적으로 바뀌면 QueryDSL 같은 타입 안전 동적 쿼리가 더 적합하다.

Jakarta Persistence 사양은 JPQL이 entity abstract schema type과 path expression을 기반으로 한다고 설명한다. 이를 실무에 적용하면 개발자는 DB 컬럼명 변경과 객체 필드명 변경의 영향을 구분하고, native SQL로 내려가야 하는 DB 고유 기능을 명확히 판단할 수 있다.

Spring Data JPA 문서는 `@Query`에서 JPQL과 native query를 모두 지원한다고 설명한다. repository에서 JPQL을 사용할 때는 count query, fetch join, parameter binding, projection을 함께 검토해야 page API와 목록 API가 안정적으로 동작한다.

## 예시

```java
@Query("""
    select new com.example.order.OrderRow(o.id, o.orderNo, c.name, o.totalAmount)
    from Order o
    join o.customer c
    where o.status = :status
      and o.createdAt between :from and :to
    order by o.createdAt desc
    """)
List<OrderRow> findRows(
        @Param("status") OrderStatus status,
        @Param("from") Instant from,
        @Param("to") Instant to
);
```

```java
@Modifying(clearAutomatically = true)
@Query("update Order o set o.status = :expired where o.status = :pending and o.createdAt < :deadline")
int expireOldPendingOrders(OrderStatus pending, OrderStatus expired, Instant deadline);
```

## 흔한 실수

1. JPQL에 테이블/컬럼 이름을 쓴다.

```java
@Query("select * from orders where order_status = :status")
List<Order> findWrong(OrderStatus status);
```

JPQL은 entity와 field 이름을 사용한다. 실제 SQL 문법을 쓰려면 `nativeQuery = true`를 명시해야 한다.

2. 값 문자열을 직접 연결한다.

```java
String jpql = "select o from Order o where o.orderNo = '" + orderNo + "'";
```

JPQL injection과 escaping 문제가 생긴다. named parameter를 사용한다.

3. bulk update 후 managed entity를 그대로 믿는다.

```java
Order order = orderRepository.findById(id).orElseThrow();
orderRepository.expireOldPendingOrders(...);
log.info("status={}", order.getStatus());
```

bulk update는 영속성 컨텍스트의 entity 상태를 자동으로 바꾸지 않는다. clear 또는 refresh가 필요하다.

4. constructor expression의 패키지명을 생략한다.

```java
@Query("select new OrderRow(o.id, o.status) from Order o")
```

JPQL constructor expression은 대개 fully qualified class name이 필요하다. 생성자 인자 타입과 순서도 정확해야 한다.

## 체크 질문

- JPQL과 SQL의 대상이 각각 무엇인지 설명해 보라.
- JPQL query 실행 전에 flush가 발생할 수 있는 이유는 무엇인가?
- Bulk update/delete 후 영속성 컨텍스트를 clear해야 하는 이유는 무엇인가?
- Constructor expression은 어떤 API 조회에 유리한가?

## 요약

JPQL은 entity와 필드를 대상으로 하는 JPA 표준 쿼리 언어이며, association path와 매핑 정보를 SQL로 변환한다. DTO projection, fetch join, bulk 연산에 유용하지만, flush 시점과 영속성 컨텍스트 우회 효과를 반드시 이해해야 한다.

## 참고 출처

- https://jakarta.ee/specifications/persistence/3.1/jakarta-persistence-spec-3.1 : JPQL 문법, path expression, bulk update/delete, constructor expression 의미를 반영했다.
- https://docs.hibernate.org/orm/current/userguide/html_single/Hibernate_User_Guide.html : JPQL/HQL 실행, flush, bulk mutation이 persistence context에 미치는 영향을 반영했다.
- https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html : Spring Data JPA `@Query`, named parameter, modifying query 사용 방식을 예시에 반영했다.

## 자체 검수

이 유닛은 `JPQL`, entity name, path expression, named parameter, constructor expression, bulk update/delete처럼 JPQL 문법과 실행에 특화된 내용으로 작성했다. 예시와 실수도 테이블명 혼동, 문자열 연결, bulk 후 stale entity, DTO 생성자 문제에 집중되어 Fetch Join이나 QueryDSL 유닛과 구별된다.
