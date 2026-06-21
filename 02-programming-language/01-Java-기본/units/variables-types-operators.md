# 변수, 타입, 연산자

## 학습 목표

- primitive type, reference type, literal, casting, overflow를 구분할 수 있다.
- 산술, 비교, 논리, 대입, 삼항, instanceof 연산자의 평가 방식을 설명할 수 있다.
- 백엔드 코드에서 금액, ID, null, boolean flag를 타입으로 안전하게 표현할 수 있다.

## 핵심 개념

변수는 값을 담는 이름이고, 타입은 그 변수가 가질 수 있는 값의 범위와 연산을 정한다. Java에는 `int`, `long`, `boolean`, `double` 같은 primitive type과 `String`, `BigDecimal`, DTO, entity 같은 reference type이 있다. primitive 변수는 값 자체를 다루고, reference 변수는 객체를 가리키는 참조를 담는다.

정수 타입은 크기가 고정되어 있다. `int`는 32-bit signed integer이고, `long`은 64-bit signed integer다. 값이 범위를 넘으면 overflow가 발생한다. 예를 들어 `int` 최댓값에 1을 더하면 예외가 아니라 음수로 돌아간다. 서버에서 누적 카운터, 파일 크기, 금액 minor unit을 다룰 때 `int`를 습관적으로 쓰면 위험하다.

실수 타입 `float`, `double`은 이진 부동소수점이다. 0.1 같은 십진 소수를 정확히 표현하지 못할 수 있으므로 돈 계산에는 보통 `BigDecimal`이나 정수 minor unit을 사용한다. Oracle Java 문서는 primitive type의 크기와 wrapper type을 명시하고, `BigDecimal`은 immutable arbitrary-precision decimal number라고 설명한다. 이 내용을 금액 처리 설명에 반영했다.

연산자는 평가 순서와 단축 평가가 중요하다. `&&`와 `||`는 short-circuit evaluation을 하므로 앞 조건만으로 결과가 결정되면 뒤 조건을 평가하지 않는다. null 체크와 method 호출을 함께 둘 때 이 특성이 자주 쓰인다.

## 동작 원리

대입은 오른쪽 값을 계산한 뒤 왼쪽 변수에 저장한다. primitive 대입은 값이 복사되고, reference 대입은 참조가 복사된다. 그래서 같은 객체를 두 변수가 가리킬 수 있다.

형 변환은 widening과 narrowing으로 나뉜다. `int`에서 `long`으로 가는 widening은 안전한 편이지만, `long`에서 `int`로 가는 narrowing은 데이터 손실이 생길 수 있어 명시적 cast가 필요하다. cast는 컴파일을 통과하게 할 뿐 값의 의미를 보장하지 않는다.

비교 연산도 타입에 따라 다르다. primitive는 `==`로 값 비교가 되지만, reference type의 `==`는 같은 객체 참조인지 비교한다. 문자열 내용 비교는 `equals`를 사용해야 한다. `Objects.equals(a, b)`는 null-safe 비교에 유용하다.

## 백엔드 실무 연결

DB의 `BIGINT` ID를 Java `int`로 받으면 서비스 초기에만 정상처럼 보이다가 데이터가 커진 뒤 깨진다. Entity ID, Kafka offset, file size, count는 처음부터 `long`을 검토한다.

금액은 `double`로 계산하지 않는다. 결제 금액, 포인트, 세금은 `BigDecimal` 또는 원/센트 단위 정수로 다룬다. 특히 JSON에서 소수 값을 받을 때 scale과 rounding 정책을 명시해야 한다.

boolean flag가 늘어나면 상태 모델을 의심한다. `isPaid`, `isCanceled`, `isRefunded`가 동시에 true가 될 수 있다면 enum `OrderStatus`가 더 안전할 수 있다.

## 예시

```java
import java.math.BigDecimal;

record Money(BigDecimal amount) {
    Money {
        if (amount.scale() > 2) {
            throw new IllegalArgumentException("scale must be <= 2");
        }
    }

    Money add(Money other) {
        return new Money(amount.add(other.amount));
    }
}
```

금액 타입을 따로 두면 `double` 오차, scale 정책 누락, 음수 허용 여부 같은 규칙을 한곳에 모을 수 있다.

## 흔한 실수

- 문자열 내용을 `==`로 비교한다.
  ```java
  if (status == "PAID") { } // 참조 비교
  if ("PAID".equals(status)) { } // 내용 비교
  ```
- 돈을 `double`로 계산한다.
  ```java
  double total = 0.1 + 0.2; // 0.30000000000000004가 될 수 있다.
  ```
- 큰 값을 `int`로 받는다.
  ```java
  int count = jdbc.queryForObject("select count(*) from orders", Integer.class);
  ```

## 체크 질문

1. primitive type과 reference type의 대입은 무엇이 복사되는가?
2. `int` overflow가 예외 없이 발생할 수 있다는 점은 어떤 서버 코드에서 위험한가?
3. `&&`의 short-circuit 특성은 null 체크에서 어떻게 쓰이는가?
4. 금액 계산에 `BigDecimal`이나 정수 minor unit을 쓰는 이유는 무엇인가?

## 요약

Java 타입은 값의 범위와 가능한 연산을 제한한다. primitive와 reference, widening/narrowing cast, overflow, floating-point 오차, `==`와 `equals` 차이를 알아야 서버 코드의 데이터 손상을 줄일 수 있다. 백엔드에서는 ID, 금액, 상태, null 가능성을 타입으로 명확히 표현하는 습관이 중요하다.

## 참고 출처

- [Oracle Java Tutorial - Primitive Data Types](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/datatypes.html): primitive type의 종류와 범위를 설명하는 데 반영했다.
- [Oracle Java 21 BigDecimal](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/math/BigDecimal.html): arbitrary-precision decimal과 scale 개념을 금액 처리 설명에 반영했다.
- [Oracle Java Tutorial - Operators](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/operators.html): 산술/비교/논리 연산자와 단축 평가 설명을 반영했다.

## 자체 검수

이 유닛은 primitive, reference, overflow, casting, BigDecimal, short-circuit, `==`/`equals`처럼 변수/타입/연산자 전용 개념으로 작성했다. 흔한 실수도 문자열 비교, 금액 실수 연산, `int` 범위 문제라 다른 Java 기본 유닛에 그대로 붙이면 초점이 맞지 않는다.
