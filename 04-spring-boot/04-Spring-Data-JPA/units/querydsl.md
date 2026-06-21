# QueryDSL

## 학습 목표

QueryDSL이 Q-type 기반으로 타입 안전한 동적 쿼리를 작성하게 해주는 도구라는 점을 이해한다. Boolean expression 조합, join/fetch join, projection, pageable query, annotation processing이 Spring Data JPA 저장소 설계에 어떤 영향을 주는지 설명할 수 있어야 한다.

## 핵심 개념

QueryDSL은 문자열 JPQL 대신 generated metamodel인 Q-type을 사용해 쿼리를 작성한다. `QOrder.order.status.eq(status)`처럼 Java 코드로 필드 접근을 표현하므로, 필드명이 바뀌면 컴파일 오류로 발견할 수 있다. 이는 문자열 기반 `@Query`가 런타임에야 깨지는 문제를 줄인다.

Q-type은 annotation processing으로 생성된다. JPA entity를 스캔해 `QOrder`, `QCustomer` 같은 클래스를 만들며, Gradle/Maven 빌드 설정이 맞지 않으면 IDE에서는 보이는데 CI에서는 실패하거나 반대로 CI만 성공하는 문제가 생길 수 있다.

동적 조건은 `BooleanExpression` 또는 `BooleanBuilder`로 조합한다. 검색 조건이 null이면 해당 predicate를 생략하고, 값이 있으면 `where`에 추가한다. 주문 상태, 기간, 고객 등급, 결제 수단이 선택적으로 들어오는 검색 API에서 QueryDSL의 장점이 크다.

Projection은 조회 결과를 DTO로 만드는 방식이다. `Projections.constructor`, `Projections.fields`, `@QueryProjection`이 있으며, 생성자 방식은 DTO 생성자 타입과 순서가 맞아야 하고, `@QueryProjection`은 DTO가 QueryDSL에 의존한다. 팀의 계층 의존성 규칙에 맞춰 선택한다.

## 동작 원리

빌드 시 annotation processor가 entity metadata를 읽어 Q-type source를 생성한다. 런타임에는 `JPAQueryFactory`가 Q-type expression tree를 만들고, QueryDSL JPA 모듈이 이를 JPQL로 직렬화한다. Hibernate는 다시 JPQL을 SQL로 변환해 실행한다.

`where`에 여러 predicate를 넘기면 null predicate는 무시하는 패턴을 만들 수 있다. 그래서 `statusEq(status)`, `createdAtGoe(from)`, `customerNameContains(keyword)` 같은 작은 메서드를 조합하면 조건 추가가 쉬워진다.

QueryDSL의 join fetch는 JPQL fetch join으로 변환된다. `leftJoin(order.customer, customer).fetchJoin()`은 customer를 함께 초기화한다. 다만 컬렉션 fetch join과 pagination의 제한은 JPQL과 동일하게 적용되므로 QueryDSL이 JPA의 fetch 제약을 없애지는 않는다.

## 백엔드 실무 연결

관리자 주문 검색은 조건 조합이 많다. 상태, 결제수단, 기간, 최소금액, 고객명, 쿠폰 사용 여부가 모두 optional이면 derived query나 `@Query` 문자열이 빠르게 복잡해진다. QueryDSL을 사용하면 조건 메서드를 조합하고, 목록 DTO와 count query를 분리해 API 성능을 관리할 수 있다.

Spring Data JPA는 Querydsl extension과 repository customization을 지원한다. 이 내용을 적용하면 기본 CRUD는 `OrderRepository extends JpaRepository`에 두고, 복잡한 검색은 `OrderQueryRepository` 또는 custom repository implementation으로 분리하는 구조가 된다.

QueryDSL 공식 문서는 타입 안전한 쿼리와 코드 생성 metamodel을 핵심 가치로 설명한다. 실무에서는 이 장점이 리팩터링 안정성으로 이어지지만, Q-type 생성 경로와 Gradle incremental build 설정을 CI에서 반드시 확인해야 한다.

## 예시

```java
public List<OrderRow> search(OrderSearchCondition condition, Pageable pageable) {
    QOrder order = QOrder.order;
    QCustomer customer = QCustomer.customer;

    return queryFactory
            .select(Projections.constructor(
                    OrderRow.class,
                    order.id,
                    order.orderNo,
                    customer.name,
                    order.totalAmount))
            .from(order)
            .join(order.customer, customer)
            .where(
                    statusEq(condition.status()),
                    createdAtBetween(condition.from(), condition.to()),
                    customerNameContains(condition.customerName()))
            .orderBy(order.createdAt.desc())
            .offset(pageable.getOffset())
            .limit(pageable.getPageSize())
            .fetch();
}
```

## 흔한 실수

1. Q-type 생성 설정을 CI에서 검증하지 않는다.

```text
cannot find symbol: class QOrder
```

로컬 IDE generated source만 믿으면 CI 빌드가 실패한다. annotation processor 설정과 generated source 경로를 빌드 스크립트에 명시한다.

2. QueryDSL이면 pagination fetch join 문제가 사라진다고 믿는다.

```java
queryFactory.selectFrom(order)
    .join(order.items, item).fetchJoin()
    .offset(pageable.getOffset())
    .limit(pageable.getPageSize())
    .fetch();
```

QueryDSL도 JPQL을 만든다. 컬렉션 fetch join과 pagination의 제약은 그대로 남는다.

3. count query에 불필요한 fetch join을 넣는다.

```java
queryFactory.select(order.count())
    .from(order)
    .join(order.items, item).fetchJoin()
    .fetchOne();
```

count에는 fetch가 필요하지 않고 JPQL 오류를 만들 수 있다. 목록 query와 count query를 분리해 필요한 join만 둔다.

4. 모든 조건을 한 메서드에 몰아넣는다.

긴 `where` 조립 코드는 읽기 어렵다. 조건별 `BooleanExpression` 메서드로 분리하면 null 처리와 테스트가 쉬워진다.

## 체크 질문

- QueryDSL의 Q-type은 언제, 어떤 방식으로 생성되는가?
- QueryDSL이 문자열 JPQL보다 리팩터링에 유리한 이유는 무엇인가?
- 동적 검색 조건을 `BooleanExpression` 메서드로 분리하면 어떤 장점이 있는가?
- QueryDSL을 사용해도 JPA fetch join 제약이 남는 이유는 무엇인가?

## 요약

QueryDSL은 Q-type과 expression API로 타입 안전한 동적 JPQL을 작성하게 해준다. 복잡한 검색 API에 강하지만, Q-type 생성 빌드 설정과 JPA fetch/pagination 제약을 함께 이해해야 운영에서 안정적으로 쓸 수 있다.

## 참고 출처

- https://querydsl.com/static/querydsl/latest/reference/html_single/ : QueryDSL Q-type, JPAQuery, projection, predicate 조합 개념을 반영했다.
- https://docs.spring.io/spring-data/jpa/reference/repositories/core-extensions.html : Spring Data repository와 Querydsl extension/customization 연결 방식을 반영했다.
- https://docs.hibernate.org/orm/current/userguide/html_single/Hibernate_User_Guide.html : QueryDSL이 생성한 JPQL이 Hibernate SQL 변환과 fetch join 제약을 따른다는 설명에 반영했다.

## 자체 검수

이 유닛은 `Q-type`, annotation processing, `BooleanExpression`, `JPAQueryFactory`, projection, QueryDSL fetchJoin처럼 QueryDSL에만 해당하는 내용을 다룬다. 예시와 실수도 Q-class 생성 실패, 동적 조건 조합, QueryDSL pagination fetch join 오해에 집중되어 JPQL 문자열 유닛과 뚜렷이 구별된다.
