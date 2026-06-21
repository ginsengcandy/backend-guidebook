# DTO

## 학습 목표

- DTO가 계층 또는 프로세스 경계에서 데이터를 전달하기 위한 객체임을 설명할 수 있다.
- request DTO, response DTO, command, entity의 차이를 이해한다.
- 백엔드 API에서 내부 도메인 모델과 외부 계약을 분리할 수 있다.

## 핵심 개념

DTO(Data Transfer Object)는 데이터를 전달하기 위한 객체다. API request body, response body, service command, query result projection에 쓰인다.

Request DTO는 외부 입력 계약이다. Validation annotation과 API 문서화 대상이 된다. Response DTO는 외부 출력 계약으로, 내부 entity 구조와 다르게 설계할 수 있다.

Entity는 persistence와 domain lifecycle을 가진다. DTO와 entity를 같은 class로 쓰면 DB schema, 도메인 규칙, 외부 API 계약이 강하게 결합된다.

## 동작 원리

Controller는 JSON request를 request DTO로 역직렬화한다. Validation을 통과한 DTO는 service command로 변환되고, service/domain 처리 결과는 response DTO로 변환된다.

DTO 변환은 수동 mapper, MapStruct 같은 mapper, record constructor 등으로 구현할 수 있다. 중요한 것은 변환 위치와 책임이 명확해야 한다는 점이다.

Response DTO는 필요한 field만 노출한다. Entity의 양방향 연관관계를 그대로 JSON으로 직렬화하면 순환 참조나 과도한 데이터 노출이 생길 수 있다.

## 백엔드 실무 연결

회원 entity에 passwordHash, internalMemo, deletedAt이 있을 수 있다. Entity를 그대로 response로 반환하면 민감 정보가 노출될 수 있다.

요청 DTO와 domain command를 분리하면 HTTP 표현과 use case 의도가 나뉜다. `CreateOrderRequest`는 JSON 모양을, `CreateOrderCommand`는 애플리케이션 작업을 표현한다.

목록 response와 상세 response는 다르게 만든다. 목록에서 모든 상세 field를 넣으면 DB 조회와 네트워크 비용이 커진다.

## 예시

```java
record CreateUserRequest(
        @NotBlank String email,
        @NotBlank String password
) {}

record UserResponse(Long id, String email) {
    static UserResponse from(User user) {
        return new UserResponse(user.id(), user.email().value());
    }
}
```

Response DTO는 passwordHash 같은 내부 field를 노출하지 않는다.

## 흔한 실수

- Entity를 response로 직접 반환한다.
  ```java
  return userRepository.findById(id).get();
  ```
- Request DTO에 도메인 행위를 넣는다.
  ```java
  request.createEntityAndSave(repository);
  ```
- 목록/상세 DTO를 하나로 합친다.
  ```java
  record UserDto(..., List<OrderDetail> allOrders) {}
  ```

## 체크 질문

1. Request DTO와 response DTO는 각각 어떤 외부 계약을 표현하는가?
2. Entity를 API DTO로 직접 사용하면 어떤 결합과 보안 문제가 생기는가?
3. DTO와 command를 분리하면 어떤 계층 경계가 명확해지는가?
4. 목록 DTO와 상세 DTO를 분리해야 하는 이유는 무엇인가?

## 요약

DTO는 경계 간 데이터 전달 객체다. Request/response DTO는 API 계약이고, entity는 domain/persistence 객체다. 백엔드에서는 DTO 변환을 통해 민감 정보 노출, 순환 참조, 과도한 조회, 내부 모델 결합을 줄인다.

## 참고 출처

- [Martin Fowler - Data Transfer Object](https://martinfowler.com/eaaCatalog/dataTransferObject.html): DTO가 호출 간 데이터를 운반하는 객체라는 설명을 반영했다.
- [Spring Framework Reference - RequestBody](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-methods/requestbody.html): request body가 객체로 변환되는 흐름을 반영했다.
- [Jackson Databind Documentation](https://github.com/FasterXML/jackson-databind): JSON과 Java 객체 매핑의 배경을 반영했다.

## 자체 검수

이 유닛은 DTO, request DTO, response DTO, command, entity exposure, mapping처럼 DTO 전용 개념으로 구성했다. 예시도 User request/response 분리라 RequestBody나 Validation 유닛과 구별된다.
