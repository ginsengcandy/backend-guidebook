# Given-When-Then

## 학습 목표

Given-When-Then이 테스트를 준비, 실행, 검증 단계로 나누어 의도를 명확히 하는 구조임을 이해한다. Arrange-Act-Assert, test readability, behavior naming, single behavior assertion을 설명할 수 있어야 한다.

## 핵심 개념

Given은 테스트 전제와 준비 단계다. 필요한 객체, fixture, stub 응답, 로그인 사용자, DB 데이터가 여기에 해당한다. Given이 길어지면 테스트 대상보다 준비가 더 복잡하다는 신호일 수 있다.

When은 실제로 검증하려는 행동을 수행하는 단계다. 보통 하나의 method 호출, HTTP 요청, command 실행이 들어간다. When이 여러 개면 테스트가 어떤 행동을 검증하는지 흐려진다.

Then은 결과 검증 단계다. 반환값, 상태 변화, 저장된 데이터, 발행된 이벤트, 예외를 확인한다. 여러 assertion을 둘 수 있지만 하나의 행동 결과를 설명해야 한다.

Arrange-Act-Assert는 Given-When-Then과 거의 같은 구조다. 테스트 프레임워크가 강제하지 않아도 주석이나 빈 줄로 단계를 분리하면 읽기 쉬워진다.

## 동작 원리

테스트 독자는 Given을 읽고 상황을 이해하고, When에서 자극을 보고, Then에서 기대 결과를 확인한다. 이 흐름이 깨지면 실패 메시지를 보기 전에도 테스트 의도를 파악하기 어렵다.

BDD 도구인 Cucumber는 Given/When/Then을 자연어 시나리오로 표현한다. 일반 JUnit 테스트에서도 메서드 이름과 코드 배치를 통해 같은 구조를 만들 수 있다.

Then 단계에서 구현 세부를 과하게 검증하면 테스트가 취약해진다. “repository.save가 한 번 호출됨”보다 “주문 상태가 PAID로 바뀜”이 비즈니스 행동을 더 잘 표현할 수 있다.

## 백엔드 실무 연결

권한 테스트에서 Given은 “다른 사용자의 주문이 존재함”, When은 “현재 사용자가 그 주문을 조회함”, Then은 “404 또는 403이 반환됨”이다. 이 구조로 쓰면 보안 테스트의 의도가 코드 리뷰에서 바로 보인다.

Cucumber의 BDD 문서는 Given/When/Then을 행동 명세로 사용하고, Google Testing Blog는 테스트 이름과 구조가 behavior를 설명해야 한다고 강조한다. 이를 반영해 테스트 이름은 `methodName_should...`보다 업무 행동을 설명하는 문장으로 작성한다.

## 예시

```java
@Test
void cannotCancelShippedOrder() {
    // Given
    Order order = Order.shipped();

    // When / Then
    assertThatThrownBy(order::cancel)
            .isInstanceOf(IllegalStateException.class);
}
```

```java
@Test
void otherUserCannotReadOrder() {
    // Given
    Long orderId = saveOrderOwnedBy(userB);

    // When & Then
    api.as(userA).get("/orders/" + orderId)
            .expectStatus().isNotFound();
}
```

## 흔한 실수

1. When이 여러 개다.

```java
service.create();
service.pay();
service.cancel();
```

실패 원인과 검증 행동이 흐려진다. 시나리오 테스트가 아니라면 하나의 행동에 집중한다.

2. Given에 테스트와 무관한 데이터가 많다.

읽기 어렵고 유지보수 비용이 크다. 필요한 fixture만 만든다.

3. Then에서 내부 구현을 검증한다.

리팩터링에 취약하다. 관찰 가능한 결과를 검증한다.

4. 테스트 이름이 구현 메서드만 반복한다.

```java
void cancelTest()
```

어떤 조건과 기대 결과인지 알 수 없다. 행동과 결과를 이름에 담는다.

## 체크 질문

- Given, When, Then은 각각 무엇을 나타내는가?
- When 단계가 여러 개면 테스트 이해가 어려워지는 이유는 무엇인가?
- BDD 도구를 쓰지 않아도 Given-When-Then 구조가 유용한 이유는 무엇인가?
- Then에서 구현 세부보다 결과를 검증해야 하는 이유는 무엇인가?

## 요약

Given-When-Then은 테스트를 전제, 행동, 결과로 나누어 읽기 쉽게 만드는 구조다. 하나의 행동을 중심으로 준비를 최소화하고, 관찰 가능한 결과를 검증하면 테스트가 문서처럼 읽힌다.

## 참고 출처

- https://cucumber.io/docs/gherkin/reference/ : Given/When/Then 시나리오 구조를 반영했다.
- https://martinfowler.com/bliki/GivenWhenThen.html : Given-When-Then의 의미와 테스트 표현 방식을 반영했다.
- https://testing.googleblog.com/2014/10/testing-on-toilet-writing-descriptive.html : 읽기 좋은 테스트 이름과 behavior 설명 원칙을 반영했다.

## 자체 검수

이 유닛은 Given, When, Then, Arrange-Act-Assert, behavior naming, readability처럼 테스트 구조화에 특화했다. 예시와 실수도 When 다중 호출, Given 과다 fixture, 테스트 이름 문제를 다뤄 fixture 관리 유닛과 다르다.
