# Entity

## 학습 목표

JPA Entity가 데이터베이스 테이블의 단순 복사본이 아니라 식별자, 생명주기, 영속성 컨텍스트, 변경 감지의 대상이라는 점을 이해한다. `@Entity`, `@Id`, `@GeneratedValue`, 기본 생성자, equals/hashCode, 컬럼 매핑이 백엔드 도메인 모델과 저장소 스키마 사이에서 어떤 제약을 만드는지 설명할 수 있어야 한다.

## 핵심 개념

Entity는 JPA가 영속성 컨텍스트에서 식별하고 관리하는 객체다. Jakarta Persistence 사양은 entity class가 `@Entity`로 표시되고, 기본 생성자를 가져야 하며, 최상위 클래스나 static inner class일 수 있다고 설명한다. 이 내용을 반영하면 Entity는 “테이블 이름이 붙은 DTO”가 아니라 JPA provider가 프록시 생성, 필드 접근, 상태 추적을 수행할 수 있도록 규칙을 만족해야 하는 객체다.

식별자는 `@Id`로 표시된다. `@GeneratedValue(strategy = IDENTITY)`는 DB auto increment와 맞물리고, `SEQUENCE`는 sequence object를 통해 값을 얻으며, Hibernate는 allocation size를 이용해 sequence 호출 횟수를 줄일 수 있다. 식별자 생성 전략은 insert 시점, JDBC batch 가능성, flush 순서에 영향을 준다.

Entity 상태는 transient, managed, detached, removed로 나뉜다. 새로 만든 객체는 transient이고, `persist` 또는 repository `save` 이후 영속성 컨텍스트에 들어가면 managed가 된다. 트랜잭션이 끝나 persistence context 밖으로 나가면 detached가 되고, `remove` 호출 후 flush되면 삭제 SQL 대상이 된다.

컬럼 매핑은 `@Column(nullable = false, length = 100)`, `@Enumerated`, `@Embedded`, `@Version` 등으로 표현한다. 단, 애플리케이션 검증과 DB 제약조건은 같은 것이 아니다. `nullable = false`는 DDL 생성 힌트와 런타임 메타데이터에 가깝고, 실제 운영 DB에는 NOT NULL 제약이 있어야 데이터 무결성이 보장된다.

## 동작 원리

JPA provider는 entity metadata를 부팅 시점에 읽어 테이블, 컬럼, 식별자, 연관관계, 접근 방식을 구성한다. field access를 쓰면 필드에 붙은 annotation을 기준으로 값을 읽고 쓰며, property access를 쓰면 getter/setter에 붙은 annotation을 기준으로 동작한다. 한 entity 안에서 접근 방식을 섞으면 예상과 다른 필드가 매핑에서 빠질 수 있다.

managed entity는 영속성 컨텍스트의 1차 캐시에 식별자 key와 함께 저장된다. 같은 트랜잭션 안에서 같은 id를 다시 조회하면 DB를 다시 읽기보다 이미 관리 중인 인스턴스를 반환한다. 이 동일성 보장 때문에 entity의 equals/hashCode를 식별자 기반으로 작성할 때, id가 생성되기 전 상태를 조심해야 한다.

flush 시점에는 영속성 컨텍스트가 managed entity의 변경을 감지하고 SQL을 만든다. insert, update, delete SQL은 즉시 실행되지 않을 수 있고, 트랜잭션 commit 또는 query 실행 전 flush mode에 따라 DB로 나간다. 따라서 entity setter를 호출했다고 바로 DB가 바뀌는 것이 아니라, 관리 상태와 flush가 함께 맞아야 한다.

## 백엔드 실무 연결

주문 서버에서 `Order` entity는 `order_id`, `status`, `total_amount`, `created_at`을 가진 테이블과 연결되지만, API 응답 DTO와는 분리하는 편이 안전하다. Entity를 그대로 JSON으로 반환하면 lazy association이 직렬화 중 열리거나, 내부 컬럼이 외부 계약으로 새어 나가거나, 양방향 연관관계가 순환 참조를 만들 수 있다.

Hibernate 공식 문서는 entity 인스턴스가 persistence context 안에서 persistent 상태가 되며 변경이 추적된다고 설명한다. 이 내용을 실무에 적용하면 `order.changeAddress(newAddress)`처럼 도메인 메서드로 상태를 바꾸고, repository `save`를 반복 호출하지 않아도 트랜잭션 commit 시 update가 발생한다는 모델을 세울 수 있다.

Vlad Mihalcea의 Hibernate 성능 글들은 식별자 생성 전략과 JDBC batching이 insert 성능에 영향을 준다고 강조한다. 예를 들어 IDENTITY는 insert 후에야 id를 알 수 있어 batch insert 최적화를 제한할 수 있으므로, 대량 적재가 중요한 테이블은 sequence 기반 전략과 allocation size를 검토한다.

## 예시

```java
@Entity
@Table(name = "orders")
public class Order {
    @Id
    @GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "order_seq")
    @SequenceGenerator(name = "order_seq", sequenceName = "order_seq", allocationSize = 50)
    private Long id;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false, length = 30)
    private OrderStatus status;

    @Column(nullable = false)
    private long totalAmount;

    protected Order() {
    }

    public Order(long totalAmount) {
        this.status = OrderStatus.CREATED;
        this.totalAmount = totalAmount;
    }

    public void pay() {
        if (status != OrderStatus.CREATED) {
            throw new IllegalStateException("Only CREATED orders can be paid");
        }
        this.status = OrderStatus.PAID;
    }
}
```

## 흔한 실수

1. Entity에 public no-args constructor만 두고 아무 곳에서나 잘못된 객체를 만들게 한다.

```java
public Order() {
}
```

JPA에는 기본 생성자가 필요하지만, 도메인 불변식을 지키려면 `protected`로 제한하고 의미 있는 생성자나 정적 팩토리를 제공한다.

2. enum을 ordinal로 저장한다.

```java
@Enumerated(EnumType.ORDINAL)
private OrderStatus status;
```

enum 순서가 바뀌면 기존 DB 값의 의미가 바뀐다. 운영 DB에는 `EnumType.STRING` 또는 명시적 converter를 쓰는 편이 안전하다.

3. generated id를 equals/hashCode에 무조건 사용한다.

```java
@Override
public int hashCode() {
    return id.hashCode();
}
```

persist 전에는 id가 null이고, persist 후 hashCode가 바뀌면 HashSet에서 객체를 찾지 못할 수 있다. 비즈니스 key가 안정적이지 않다면 entity equality 전략을 팀 규칙으로 정한다.

4. Entity를 API 응답으로 그대로 반환한다.

```java
@GetMapping("/orders/{id}")
public Order get(@PathVariable Long id) {
    return orderRepository.findById(id).orElseThrow();
}
```

lazy loading, 순환 참조, 내부 필드 노출이 발생할 수 있다. 응답 DTO로 변환하고 필요한 연관 데이터만 명시적으로 조회한다.

## 체크 질문

- JPA Entity에 기본 생성자가 필요한 이유는 무엇인가?
- `IDENTITY`와 `SEQUENCE` 식별자 전략은 insert 시점과 batch 처리에 어떤 차이를 만들 수 있는가?
- managed entity와 detached entity의 가장 중요한 차이는 무엇인가?
- Entity를 API DTO처럼 외부로 그대로 반환하면 어떤 문제가 생길 수 있는가?

## 요약

Entity는 JPA가 식별자와 상태를 관리하는 영속 객체이며, 테이블 매핑뿐 아니라 생명주기와 변경 감지의 중심이다. 좋은 Entity 설계는 기본 생성자, 식별자 전략, enum 저장 방식, API DTO 분리, 도메인 메서드를 함께 고려한다.

## 참고 출처

- https://jakarta.ee/specifications/persistence/3.1/jakarta-persistence-spec-3.1 : Entity class 규칙, 식별자, 생명주기 개념을 반영했다.
- https://docs.hibernate.org/orm/current/userguide/html_single/Hibernate_User_Guide.html : Hibernate의 entity state, identifier generator, persistence context 동작을 반영했다.
- https://docs.spring.io/spring-data/jpa/reference/jpa/entity-persistence.html : Spring Data JPA의 entity 저장 방식과 repository save 동작 배경을 반영했다.

## 자체 검수

이 유닛은 `@Entity`, `@Id`, `@GeneratedValue`, `transient/managed/detached/removed`, `EnumType.STRING`, 식별자 생성 전략처럼 Entity에만 필요한 용어로 구성했다. 예시와 실수도 생성자 접근 제한, enum ordinal, equals/hashCode, DTO 분리에 집중되어 Repository나 JPQL 유닛에 그대로 붙일 수 없다.
