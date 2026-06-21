# 제네릭

## 학습 목표

- generic type, type parameter, bounded type, wildcard를 설명할 수 있다.
- type erasure 때문에 런타임에 제네릭 타입 정보가 제한된다는 점을 이해한다.
- 백엔드 DTO, repository, response wrapper, collection API에서 타입 안전성을 활용할 수 있다.

## 핵심 개념

제네릭은 클래스, 인터페이스, 메서드가 다룰 타입을 나중에 지정하게 하는 기능이다. `List<String>`은 문자열 리스트라는 타입 정보를 컴파일러에게 알려 `Integer`를 넣는 실수를 막는다.

Type parameter는 `T`, `E`, `K`, `V` 같은 이름으로 표현한다. `Optional<T>`, `Map<K,V>`, `Response<T>`처럼 실제 타입을 외부에서 주입한다. bounded type parameter는 `T extends Number`처럼 허용 타입의 상한을 제한한다.

Wildcard는 `?`, `? extends T`, `? super T`로 표현한다. `? extends T`는 T의 하위 타입을 생산하는 source에 적합하고, `? super T`는 T를 소비하는 sink에 적합하다. 흔히 PECS(Producer Extends, Consumer Super)로 기억한다.

## 동작 원리

Java 제네릭은 type erasure를 사용한다. 컴파일러가 타입 체크와 cast 삽입을 수행하고, 런타임에는 많은 제네릭 타입 정보가 지워진다. 그래서 `new List<String>[]` 같은 generic array creation이 제한되고, `List<String>`과 `List<Integer>`를 런타임 class로 구분하기 어렵다.

Raw type은 제네릭 이전 코드와의 호환성을 위해 남아 있지만 타입 안전성을 잃는다. `List raw = new ArrayList<String>()`에 `Integer`를 넣으면 컴파일 경고만 나고, 나중에 `String`으로 꺼낼 때 `ClassCastException`이 난다.

Generic method는 method 단위로 타입 파라미터를 둔다. `static <T> T require(T value)`처럼 입력과 출력 타입의 관계를 표현할 수 있다. API wrapper나 mapper에서 자주 사용된다.

## 백엔드 실무 연결

공통 API 응답을 `ApiResponse<T>`로 만들면 `ApiResponse<UserDto>`, `ApiResponse<List<OrderDto>>`처럼 body 타입을 보존할 수 있다. Object로 두면 매번 cast가 필요하고 런타임 오류가 늦게 터진다.

Repository나 client adapter도 제네릭을 활용한다. 하지만 JPA entity type, ID type을 너무 추상화하면 쿼리 의미가 흐려질 수 있다. 타입 안전성과 읽기 쉬운 도메인 API 사이의 균형이 필요하다.

JSON 역직렬화에서는 type erasure가 문제다. `List<UserDto>` 타입을 런타임에 알리려면 Jackson `TypeReference` 같은 장치가 필요하다.

## 예시

```java
record ApiResponse<T>(String code, T data) {
    static <T> ApiResponse<T> ok(T data) {
        return new ApiResponse<>("OK", data);
    }
}

ApiResponse<UserDto> response = ApiResponse.ok(new UserDto(1L, "kim"));
```

응답 wrapper가 `T`를 보존하므로 호출자는 `data()`의 타입을 컴파일 시점에 알 수 있다.

## 흔한 실수

- raw type을 사용한다.
  ```java
  List users = new ArrayList<UserDto>();
  users.add("not user");
  ```
- wildcard를 과도하게 써서 API 사용을 어렵게 만든다.
  ```java
  List<? extends User> users = new ArrayList<User>();
  users.add(new User()); // 추가 불가
  ```
- 런타임에 `List<String>` 타입을 직접 확인하려 한다.
  ```java
  if (value instanceof List<String>) { } // 컴파일 불가
  ```

## 체크 질문

1. 제네릭이 컴파일 시점 타입 안전성을 높이는 방식은 무엇인가?
2. Type erasure 때문에 발생하는 제약은 무엇인가?
3. `? extends T`와 `? super T`는 각각 어떤 상황에 어울리는가?
4. JSON 역직렬화에서 `List<UserDto>` 타입 보존이 필요한 이유는 무엇인가?

## 요약

제네릭은 타입을 파라미터화해 컴파일 시점 타입 안전성을 제공한다. bounded type, wildcard, generic method로 타입 관계를 표현할 수 있지만, type erasure 때문에 런타임 타입 정보는 제한된다. 백엔드에서는 API wrapper, DTO list, repository, JSON 역직렬화에서 제네릭 이해가 중요하다.

## 참고 출처

- [Oracle Java Tutorial - Generics](https://docs.oracle.com/javase/tutorial/java/generics/index.html): generic type, method, bounded parameter, wildcard 기본 개념을 반영했다.
- [Oracle Java Tutorial - Type Erasure](https://docs.oracle.com/javase/tutorial/java/generics/erasure.html): type erasure와 런타임 제약을 반영했다.
- [Oracle Java 21 Class](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Class.html): 런타임 class 정보와 제네릭 타입 정보의 차이를 설명하는 배경으로 참고했다.

## 자체 검수

이 유닛은 type parameter, wildcard, bounded type, type erasure, raw type, PECS, generic method처럼 제네릭 전용 개념으로 구성했다. 흔한 실수도 raw type과 wildcard 추가 불가, `instanceof List<String>` 제약이라 컬렉션 일반 설명과 구별된다.
