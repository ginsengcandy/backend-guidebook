# Validation

## 학습 목표

- Bean Validation이 request DTO의 입력 규칙을 선언적으로 검증하는 방식임을 설명할 수 있다.
- `@Valid`, `@Validated`, constraint annotation, BindingResult, MethodArgumentNotValidException을 이해한다.
- 백엔드에서 입력 검증과 도메인 규칙 검증을 구분할 수 있다.

## 핵심 개념

Validation은 외부 입력이 API 계약을 만족하는지 확인하는 과정이다. Bean Validation은 `@NotNull`, `@NotBlank`, `@Size`, `@Min`, `@Email` 같은 annotation으로 DTO field 규칙을 표현한다.

`@Valid`는 request body나 method argument에 validation을 적용한다. `@Validated`는 Spring의 validation 확장으로 validation group이나 method validation에 쓰인다.

입력 검증은 도메인 규칙 전체가 아니다. "email 형식이 맞는가"는 DTO validation에 적합하지만, "이미 가입된 이메일인가"는 DB 조회가 필요한 비즈니스 검증이다.

## 동작 원리

Request body가 DTO로 역직렬화된 뒤 validation이 실행된다. 실패하면 Spring MVC는 `MethodArgumentNotValidException`을 발생시킬 수 있다.

BindingResult를 argument로 받으면 Controller가 validation 결과를 직접 처리할 수 있다. 하지만 API 전역 오류 형식을 통일하려면 `@ControllerAdvice`에서 처리하는 방식이 일반적이다.

Custom constraint는 annotation과 validator를 만들어 구현한다. 단순 형식 검증에는 유용하지만 DB 조회가 필요한 검증을 validator에 넣으면 의존성과 성능 문제가 생길 수 있다.

## 백엔드 실무 연결

Request DTO validation은 controller 진입 초기에 잘못된 요청을 거절해 service가 전제 조건을 덜 신경 쓰게 한다. 그러나 service/domain은 여전히 핵심 invariant를 지켜야 한다.

검증 오류 응답은 field, rejected value, reason, error code를 구조화하면 프론트엔드가 처리하기 쉽다. 단, password 같은 민감 값은 rejected value에 포함하지 않는다.

Validation group은 생성/수정 API에서 필수 field가 다를 때 쓸 수 있지만, 복잡해지면 DTO를 분리하는 편이 더 명확할 수 있다.

## 예시

```java
record CreateUserRequest(
        @NotBlank @Email String email,
        @NotBlank @Size(min = 8, max = 72) String password
) {}

@PostMapping("/users")
UserResponse create(@Valid @RequestBody CreateUserRequest request) {
    return userService.create(request);
}
```

JSON 변환 이후 DTO field 규칙을 검증한다. 중복 이메일 검사는 service에서 unique constraint와 함께 처리한다.

## 흔한 실수

- `@Valid`를 빼먹어 annotation이 실행되지 않는다.
  ```java
  create(@RequestBody CreateUserRequest request)
  ```
- 도메인 규칙을 DTO validation에 과도하게 넣는다.
  ```java
  @UniqueEmail // 내부에서 DB 조회
  ```
- 민감한 rejected value를 그대로 응답한다.
  ```json
  {"field":"password","rejectedValue":"plain-password"}
  ```

## 체크 질문

1. `@Valid`는 request body 변환 전후 중 언제 적용되는가?
2. DTO validation과 도메인 규칙 검증은 어떻게 다른가?
3. Validation group을 남용하면 DTO 설계에 어떤 문제가 생길 수 있는가?
4. 검증 오류 응답에서 민감 값을 제외해야 하는 이유는 무엇인가?

## 요약

Validation은 외부 입력의 형식과 기본 제약을 검사한다. Bean Validation annotation과 `@Valid`를 사용하면 request DTO 규칙을 선언적으로 표현할 수 있다. 백엔드에서는 DTO 검증, 도메인 invariant, DB unique constraint를 역할별로 나누고 오류 응답을 구조화해야 한다.

## 참고 출처

- [Spring Framework Reference - Validation](https://docs.spring.io/spring-framework/reference/core/validation/beanvalidation.html): Spring Bean Validation 통합을 반영했다.
- [Spring Framework Reference - @RequestBody Validation](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-methods/requestbody.html): request body validation 흐름을 반영했다.
- [Jakarta Bean Validation Specification](https://jakarta.ee/specifications/bean-validation/): constraint annotation과 validation model을 반영했다.

## 자체 검수

이 유닛은 Bean Validation, `@Valid`, constraint annotation, BindingResult, MethodArgumentNotValidException, validation group처럼 Validation 전용 개념으로 구성했다. 예시도 사용자 생성 DTO 검증이라 RequestBody 변환과 도메인 규칙 유닛과 구별된다.
