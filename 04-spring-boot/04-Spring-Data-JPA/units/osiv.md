# OSIV

## 학습 목표

OSIV(Open Session In View)가 웹 요청 전체 동안 JPA persistence context를 열어 두는 패턴이라는 점을 이해한다. Lazy loading 편의, controller/view 계층 DB 접근, 커넥션 점유, 트랜잭션 경계 흐림, `spring.jpa.open-in-view` 설정이 백엔드 API 서버에 어떤 영향을 주는지 설명할 수 있어야 한다.

## 핵심 개념

OSIV는 Open Session In View 또는 Open EntityManager In View 패턴을 말한다. Spring Boot의 `spring.jpa.open-in-view`가 켜져 있으면 웹 요청 시작부터 응답 렌더링까지 EntityManager가 열려 있어, 서비스 트랜잭션이 끝난 뒤 controller나 view에서 lazy association을 접근해도 로딩이 가능해질 수 있다.

Persistence context와 transaction은 같은 것이 아니다. OSIV가 켜져 있으면 persistence context는 요청 전체에 열려 있을 수 있지만, 서비스 계층 `@Transactional`이 끝난 뒤에는 DB 트랜잭션이 끝났을 수 있다. 이후 lazy loading은 별도의 auto-commit 쿼리로 실행될 수 있어 일관성과 성능 예측이 흐려진다.

LazyInitializationException을 숨기는 효과가 있다. OSIV가 켜져 있으면 controller에서 entity를 DTO로 변환하거나 JSON serializer가 lazy field를 건드려도 예외가 나지 않을 수 있다. 하지만 이 편의 때문에 필요한 데이터를 서비스 계층에서 명시적으로 조회하는 설계가 약해질 수 있다.

커넥션 점유는 중요한 운영 위험이다. 요청 처리 중 외부 API 호출이나 파일 업로드가 길어지는 동안 persistence context가 DB connection을 계속 점유하면 HikariCP active connection이 증가하고, 다른 요청이 connection pool 대기 상태에 빠질 수 있다. 구현과 시점에 따라 connection acquisition은 달라질 수 있지만, OSIV는 DB 접근 범위가 view/controller까지 늘어나는 위험을 만든다.

## 동작 원리

Spring의 OpenEntityManagerInViewFilter 또는 interceptor는 요청 시작 시 EntityManager를 생성해 현재 스레드에 바인딩한다. service method의 `@Transactional`은 같은 EntityManager를 사용해 트랜잭션을 시작하고 commit/rollback한다. 요청이 끝날 때 filter가 EntityManager를 닫는다.

트랜잭션이 끝난 뒤에도 EntityManager가 열려 있으면 lazy proxy 초기화가 가능하다. 이때 SQL은 이미 종료된 서비스 트랜잭션 밖에서 실행될 수 있다. 같은 API 응답을 만드는 중 여러 lazy association을 건드리면 controller/view 단계에서 N+1이 발생해도 서비스 코드만 봐서는 잘 보이지 않는다.

`spring.jpa.open-in-view=false`로 끄면 service transaction 밖 lazy loading이 실패한다. 처음에는 `LazyInitializationException`이 늘어날 수 있지만, 이것은 필요한 데이터를 fetch join, DTO projection, entity graph로 명시하도록 강제하는 신호가 된다.

## 백엔드 실무 연결

JSON API 서버에서는 OSIV를 끄고 service 계층 안에서 응답 DTO를 완성하는 방식을 선호하는 팀이 많다. 주문 상세 API라면 repository query에서 `customer`, `delivery`, 필요한 `items`를 명시적으로 가져오고, 트랜잭션 안에서 `OrderDetailResponse`를 만든 뒤 controller는 DTO만 반환한다.

Spring Boot 문서는 JPA open-in-view 설정을 제공하고, 기본값 관련 경고를 통해 view rendering 중 query가 발생할 수 있음을 알려준다. 이 내용을 실무에 적용하면 신규 프로젝트에서 OSIV 기본값을 그대로 두지 않고, API 서버 성격과 팀의 fetch 전략에 맞춰 명시적으로 true/false를 결정한다.

Baeldung과 여러 JPA 실무 글은 OSIV가 lazy loading 예외를 줄이는 대신 성능 문제와 계층 책임 흐림을 만들 수 있다고 설명한다. 이 관점을 반영하면 OSIV는 “켜면 편한 옵션”이 아니라, controller에서 DB 접근이 일어날 수 있음을 허용하는 아키텍처 선택이다.

## 예시

```yaml
spring:
  jpa:
    open-in-view: false
```

```java
@Transactional(readOnly = true)
public OrderDetailResponse getDetail(Long id) {
    Order order = orderRepository.findDetail(id).orElseThrow();
    return OrderDetailResponse.from(order);
}
```

```java
@GetMapping("/orders/{id}")
public OrderDetailResponse get(@PathVariable Long id) {
    return orderService.getDetail(id);
}
```

## 흔한 실수

1. OSIV가 켜져 있으니 controller에서 entity를 탐색한다.

```java
Order order = orderService.find(id);
return order.getItems().stream()
        .map(item -> item.getProduct().getName())
        .toList();
```

controller 단계에서 N+1이 발생할 수 있다. 필요한 데이터는 service transaction 안에서 조회하고 DTO로 반환한다.

2. OSIV를 끄고 fetch plan을 보강하지 않는다.

```yaml
spring:
  jpa:
    open-in-view: false
```

설정만 끄면 lazy association 접근 지점에서 예외가 터진다. fetch join, entity graph, DTO projection으로 API별 조회를 명시해야 한다.

3. 외부 API 호출과 DB session 범위를 섞는다.

```java
Order order = orderRepository.findById(id).orElseThrow();
paymentClient.approve(...);
return order.getCustomer().getName();
```

긴 외부 호출 뒤 lazy loading이 발생하면 요청 시간이 길고 DB 접근 시점도 늦어진다. 외부 호출 전후의 트랜잭션과 조회 범위를 분리한다.

4. OSIV 상태를 환경별로 다르게 둔다.

개발은 true, 운영은 false이면 개발에서 못 본 `LazyInitializationException`이 운영에서 발생한다. 환경별 차이를 둔다면 테스트도 운영 설정으로 검증한다.

## 체크 질문

- OSIV가 켜져 있을 때 persistence context와 transaction 범위는 어떻게 달라질 수 있는가?
- OSIV가 LazyInitializationException을 줄이면서도 위험할 수 있는 이유는 무엇인가?
- API 서버에서 OSIV를 끄려면 repository/service 계층에 어떤 보강이 필요한가?
- controller 단계 lazy loading이 장애 분석을 어렵게 만드는 이유는 무엇인가?

## 요약

OSIV는 웹 요청 전체에 EntityManager를 열어 lazy loading 편의를 제공하지만, DB 접근 범위를 controller/view까지 확장한다. API 서버에서는 OSIV 설정을 명시적으로 결정하고, 끄는 경우 service 계층에서 fetch plan과 DTO 변환을 완료하는 구조가 필요하다.

## 참고 출처

- https://docs.spring.io/spring-boot/reference/data/sql.html : Spring Boot JPA open-in-view 설정과 관련 경고 동작을 반영했다.
- https://docs.spring.io/spring-framework/reference/data-access/orm/jpa.html : OpenEntityManagerInViewFilter와 JPA EntityManager 바인딩 개념을 반영했다.
- https://docs.hibernate.org/orm/current/userguide/html_single/Hibernate_User_Guide.html : lazy loading, session/persistence context 범위, proxy 초기화 동작을 반영했다.

## 자체 검수

이 유닛은 `Open Session In View`, `spring.jpa.open-in-view`, `OpenEntityManagerInViewFilter`, 요청 범위 persistence context, controller lazy loading처럼 OSIV에 한정된 주제를 다룬다. 예시와 실수도 OSIV false 설정, DTO 변환 위치, 외부 API 호출과 lazy loading 혼합 문제에 집중되어 트랜잭션 범위 일반 문서와 구별된다.
