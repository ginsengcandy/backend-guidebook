# 클래스와 객체

## 학습 목표

- class, object, field, method, constructor, reference, identity를 설명할 수 있다.
- 객체 생성과 참조 공유가 상태 변경에 어떤 영향을 주는지 이해한다.
- DTO, entity, value object, service 객체를 백엔드 코드에서 구분할 수 있다.

## 핵심 개념

클래스는 객체를 만들기 위한 설계도다. 필드는 객체가 가진 상태이고, 메서드는 객체가 수행하는 동작이다. 생성자는 객체가 유효한 초기 상태로 만들어지도록 돕는다.

객체는 heap에 생성되고 변수는 그 객체를 가리키는 reference를 가진다. 두 변수가 같은 객체를 참조하면 한쪽에서 필드를 바꾼 결과가 다른 쪽에서도 보인다. 이 특성은 의도적 공유에는 유용하지만, DTO 재사용이나 mutable field 노출에서 버그를 만든다.

Identity와 equality는 다르다. identity는 같은 객체인가의 문제이고, equality는 논리적으로 같은 값인가의 문제다. Java의 기본 `Object.equals`는 identity 비교지만, value object는 필드 값 기반 equals/hashCode를 구현해야 한다.

## 동작 원리

`new User("a")`를 호출하면 JVM은 객체 메모리를 할당하고 필드 기본값을 채운 뒤 생성자 코드를 실행한다. 생성자가 끝나면 참조가 변수에 대입된다. 생성자 안에서 유효성 검사를 하면 잘못된 상태의 객체 생성을 막을 수 있다.

메서드는 객체의 상태를 읽거나 바꿀 수 있다. 상태 변경 메서드가 많고 제약이 흩어져 있으면 객체 invariant가 깨지기 쉽다. 예를 들어 `Order`의 `status`를 public setter로 바꾸게 두면 결제 전 배송 완료 같은 상태가 가능해진다.

Record는 얕은 immutable data carrier를 만들 때 유용하다. DTO나 value object에 적합하지만, 모든 도메인 객체를 record로 만들면 상태 전이 메서드와 invariant 표현이 어색할 수 있다.

## 백엔드 실무 연결

DTO는 계층 간 데이터 전달에 사용하고, entity는 식별자와 생명주기를 가진 도메인 객체로 다룬다. value object는 금액, 이메일, 기간처럼 식별자보다 값 자체가 중요한 개념을 표현한다.

Service 객체는 보통 상태를 가지지 않거나 thread-safe해야 한다. Spring singleton service에 요청별 필드를 두면 여러 요청이 같은 객체 필드를 공유한다. 객체의 lifetime과 scope를 알고 설계해야 한다.

불변 객체는 동시성 버그와 방어 복사를 줄인다. 요청 DTO를 내부 도메인 객체로 변환한 뒤, 외부에서 리스트를 수정할 수 없게 `List.copyOf`를 사용하는 식이다.

## 예시

```java
import java.util.List;

class Order {
    private final long id;
    private final List<OrderLine> lines;

    Order(long id, List<OrderLine> lines) {
        if (lines.isEmpty()) {
            throw new IllegalArgumentException("order lines required");
        }
        this.id = id;
        this.lines = List.copyOf(lines);
    }

    int totalQuantity() {
        return lines.stream().mapToInt(OrderLine::quantity).sum();
    }
}
```

생성자에서 빈 주문을 막고 `List.copyOf`로 외부 리스트 변경을 차단한다. 객체 생성 시 invariant를 세우는 방식이다.

## 흔한 실수

- mutable 내부 리스트를 그대로 노출한다.
  ```java
  List<OrderLine> getLines() { return lines; }
  ```
- singleton service에 요청별 상태를 저장한다.
  ```java
  private Long currentUserId; // 여러 요청이 공유
  ```
- 생성자 검증 없이 잘못된 상태 객체를 허용한다.
  ```java
  new Order(id, List.of()); // 빈 주문이 생성됨
  ```

## 체크 질문

1. 객체 reference 공유는 어떤 종류의 버그를 만들 수 있는가?
2. constructor에서 invariant를 검증하는 이유는 무엇인가?
3. identity와 equality는 어떻게 다른가?
4. Spring singleton service가 요청별 field를 가지면 왜 위험한가?

## 요약

클래스는 상태와 동작을 정의하고 객체는 heap에 생성되는 실행 중 인스턴스다. 객체 설계에서는 생성자 검증, 참조 공유, equality, mutability, scope가 중요하다. 백엔드에서는 DTO, entity, value object, service의 책임과 lifetime을 구분해야 한다.

## 참고 출처

- [Oracle Java Tutorial - Classes](https://docs.oracle.com/javase/tutorial/java/javaOO/classes.html): class, field, method 구조를 반영했다.
- [Oracle Java Tutorial - Objects](https://docs.oracle.com/javase/tutorial/java/javaOO/objects.html): 객체 생성과 reference 사용 설명을 반영했다.
- [Oracle Java 21 Record](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Record.html): record가 data carrier에 적합한 모델임을 DTO/value object 설명에 반영했다.

## 자체 검수

이 유닛은 class, object, field, method, constructor, reference, identity, invariant, DTO/entity/value object처럼 클래스와 객체 설계 전용 개념으로 구성했다. 흔한 실수도 mutable 노출과 singleton field 공유라 타입/연산자나 조건문 문서와 구별된다.
