# Fixture 관리

## 학습 목표

Fixture가 테스트에 필요한 객체와 데이터이며, 관리 방식이 테스트 가독성과 유지보수성을 좌우한다는 점을 이해한다. Test data builder, object mother, factory method, minimal fixture, database fixture, fixture smell을 설명할 수 있어야 한다.

## 핵심 개념

Fixture는 테스트 실행 전에 필요한 상태다. 도메인 객체, DB row, 인증 사용자, HTTP token, mock 응답, 파일이 모두 fixture가 될 수 있다. fixture가 테스트 의도를 가리면 실패 원인 파악이 어렵다.

Minimal fixture는 테스트에 필요한 최소 데이터만 만드는 원칙이다. 주문 취소 테스트에 배송지, 쿠폰, 결제수단까지 모두 필요하지 않다면 만들지 않는다. 불필요한 fixture는 테스트를 깨지기 쉽게 만든다.

Test data builder는 필요한 값만 바꿔 객체를 만드는 패턴이다. `anOrder().status(SHIPPED).build()`처럼 기본값을 제공하고 테스트마다 중요한 차이만 드러낸다. Object Mother는 대표 객체를 정적 메서드로 제공하지만 커질수록 숨은 의존이 생길 수 있다.

Database fixture는 통합 테스트에서 DB 상태를 준비하는 데이터다. SQL script, repository save, factory를 사용할 수 있다. 중요한 것은 테스트가 어떤 row를 필요로 하는지 읽히고, 테스트 간 충돌하지 않게 만드는 것이다.

## 동작 원리

테스트는 Given 단계에서 fixture를 만든다. builder나 factory는 유효한 기본 객체를 제공하고, 테스트는 관심 필드만 override한다. 이렇게 하면 생성자 변경이나 필수 필드 추가가 모든 테스트를 깨뜨리는 것을 줄인다.

Fixture는 너무 공유되면 위험하다. 전역 `defaultOrder`를 여러 테스트가 수정하면 순서 의존성이 생긴다. 공유 fixture는 immutable하게 만들거나 테스트마다 새 인스턴스를 생성한다.

Fixture 이름은 업무 의미를 드러내야 한다. `order1`, `user2`보다 `shippedOrder`, `otherUserOrder`가 테스트 의도를 더 잘 보여준다.

## 백엔드 실무 연결

주문 도메인 테스트에서 `OrderFixture.paidOrder()`와 `OrderFixture.shippedOrder()`를 제공하면 각 테스트는 상태 전이 조건에 집중할 수 있다. Repository 테스트에서는 `saveOrderOwnedBy(user)`처럼 owner 조건을 드러내는 fixture helper가 IDOR 테스트를 읽기 쉽게 만든다.

Meszaros의 xUnit Test Patterns는 test fixture와 test data builder/object mother 패턴을 체계화했다. Google Testing Blog도 테스트 데이터가 테스트 의도를 가리지 않아야 한다고 강조한다. 이를 반영해 fixture helper는 편리함보다 가독성과 격리를 기준으로 관리한다.

## 예시

```java
class OrderFixture {
    static OrderBuilder anOrder() {
        return new OrderBuilder()
                .status(OrderStatus.CREATED)
                .totalAmount(10_000);
    }
}

Order shippedOrder = OrderFixture.anOrder()
        .status(OrderStatus.SHIPPED)
        .build();
```

## 흔한 실수

1. 모든 테스트가 거대한 공통 fixture를 쓴다.

조금만 schema가 바뀌어도 많은 테스트가 깨진다. 테스트별 필요한 최소 fixture를 만든다.

2. Fixture helper 이름이 의미를 숨긴다.

```java
createOrderA()
```

어떤 상태인지 알 수 없다. `createShippedOrderOwnedBy(user)`처럼 의미를 담는다.

3. 공유 fixture를 테스트에서 수정한다.

다른 테스트에 영향이 간다. 테스트마다 새 객체를 생성한다.

4. DB fixture를 SQL 파일 하나에 모두 넣는다.

테스트가 어떤 데이터에 의존하는지 알기 어렵다. 테스트 근처에서 필요한 데이터를 만든다.

## 체크 질문

- Fixture가 테스트 의도를 가릴 때 어떤 문제가 생기는가?
- Test data builder가 생성자 변경에 더 강한 이유는 무엇인가?
- Minimal fixture 원칙이 테스트 유지보수에 주는 장점은 무엇인가?
- DB fixture를 테스트 가까이에 두는 것이 가독성에 유리한 이유는 무엇인가?

## 요약

Fixture 관리는 테스트에 필요한 상태를 읽기 쉽고 독립적으로 만드는 작업이다. Minimal fixture, test data builder, 의미 있는 helper 이름, 테스트별 새 인스턴스 생성으로 테스트 의도와 안정성을 지킨다.

## 참고 출처

- https://martinfowler.com/bliki/TestDataBuilder.html : Test Data Builder 패턴과 테스트 데이터 가독성을 반영했다.
- http://xunitpatterns.com/Test%20Fixture.html : xUnit Test Patterns의 fixture 개념과 관리 방식을 반영했다.
- https://testing.googleblog.com/2017/07/code-health-to-comment-or-not-to-comment.html : 테스트 코드 가독성과 의도 표현 관점을 반영했다.

## 자체 검수

이 유닛은 fixture, test data builder, object mother, minimal fixture, database fixture처럼 테스트 데이터 관리에 특화했다. 예시와 실수도 거대한 공통 fixture, 의미 없는 helper, 공유 fixture 수정 문제를 다뤄 테스트 격리 유닛과 구별된다.
