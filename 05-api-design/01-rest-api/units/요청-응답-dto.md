# 요청/응답 DTO

## 학습 목표

요청 DTO와 응답 DTO가 API 계약을 표현하며 내부 Entity와 분리되어야 한다는 점을 이해한다. Validation, null 처리, 입력/출력 모델 분리, backward compatibility, 민감정보 제거, Jackson 직렬화가 백엔드 API에 어떤 영향을 주는지 설명할 수 있어야 한다.

## 핵심 개념

Request DTO는 클라이언트가 서버에 보내는 입력 계약이다. 필수 필드, 값 범위, 문자열 길이, enum 허용값, nested object 구조를 validation annotation과 문서로 표현한다. 입력 DTO는 도메인 명령으로 변환되어야 하며, Entity setter를 직접 열어두는 방식과 다르다.

Response DTO는 서버가 클라이언트에 반환하는 출력 계약이다. 내부 id, 상태명, 표시 텍스트, 생성일, 링크 같은 클라이언트 필요 정보를 담는다. Entity의 모든 필드를 그대로 내보내면 lazy loading, 순환 참조, 민감정보 노출, 컬럼 변경 전파 문제가 생긴다.

입력 모델과 출력 모델은 분리하는 편이 안전하다. 회원 생성 요청에는 password가 있지만 응답에는 password가 없어야 한다. 주문 생성 요청에는 item list가 있지만 응답에는 주문번호와 상태, 결제 만료 시간이 포함될 수 있다.

Null과 optional field는 명확히 정의해야 한다. 생성 요청에서 null은 오류일 수 있고, PATCH 요청에서 null은 값 삭제일 수 있다. 응답에서 null을 생략할지 명시할지도 클라이언트 파서와 호환성에 영향을 준다.

## 동작 원리

Spring MVC는 request body를 `HttpMessageConverter`로 DTO 객체에 역직렬화한다. Bean Validation이 적용되면 controller 진입 전 또는 argument binding 단계에서 validation이 수행되고, 실패 시 validation error가 발생한다. 이후 service는 DTO를 도메인 command로 변환한다.

응답 DTO는 Jackson 같은 serializer가 JSON으로 변환한다. 날짜 형식, enum 직렬화, null 포함 여부, property naming strategy가 외부 계약이 된다. 서버 내부 enum 이름을 그대로 노출하면 enum rename도 API breaking change가 될 수 있다.

Backward compatibility는 DTO 진화의 핵심이다. 응답 필드 추가는 대체로 호환되지만 필드 삭제, 타입 변경, 의미 변경은 클라이언트를 깨뜨린다. 요청 필드 추가도 필수로 만들면 구버전 클라이언트가 실패한다.

## 백엔드 실무 연결

주문 생성 API는 `CreateOrderRequest`를 받고, service에서는 `CreateOrderCommand`로 변환한다. 이 분리는 API 입력 검증과 도메인 실행 모델을 분리해 테스트를 쉽게 만든다. 주문 응답은 `OrderResponse`로 만들어 내부 `costPrice`, `fraudScore`, `deletedAt` 같은 필드를 숨긴다.

Google API Improvement Proposals는 request/response message를 명확히 정의하고 backward compatibility를 중시한다. Microsoft 가이드도 API 계약 안정성과 명확한 schema를 강조한다. 이 내용을 반영하면 DTO 변경은 DB 변경보다 더 보수적으로 다룬다.

실무 장애로는 Entity를 응답으로 내보내다 `@OneToMany` lazy collection이 직렬화되어 N+1이 터지는 경우가 많다. DTO 변환 단계에서 필요한 값만 조회하면 성능과 보안 노출을 동시에 통제할 수 있다.

## 예시

```java
public record CreateOrderRequest(
        @NotEmpty List<CreateOrderItemRequest> items,
        @NotNull Long shippingAddressId
) {
    public CreateOrderCommand toCommand(Long userId) {
        return new CreateOrderCommand(userId, shippingAddressId, items);
    }
}

public record OrderResponse(
        String orderId,
        String status,
        long totalAmount,
        Instant createdAt
) {
}
```

## 흔한 실수

1. Entity를 request body로 직접 받는다.

```java
public Order create(@RequestBody Order order) {
    return orderRepository.save(order);
}
```

클라이언트가 status, id, internal flag를 조작할 수 있다. request DTO로 허용 필드만 받는다.

2. Entity를 그대로 응답한다.

```java
return orderRepository.findById(id).orElseThrow();
```

lazy loading, 순환 참조, 민감정보 노출이 생긴다. response DTO로 변환한다.

3. 새 요청 필드를 바로 필수로 추가한다.

구버전 앱이 업데이트 전까지 실패한다. optional로 추가하고 서버 기본값 또는 버전 전략을 둔다.

4. enum 이름을 외부 계약으로 노출한다.

```json
{"status":"PAYMENT_WAITING_INTERNAL_REVIEW"}
```

내부 enum rename이 API breaking change가 된다. 외부 코드 체계를 별도로 관리한다.

## 체크 질문

- Request DTO와 Entity를 분리해야 하는 이유는 무엇인가?
- Response DTO가 lazy loading 문제를 줄이는 방식은 무엇인가?
- 응답 필드 추가와 삭제 중 어떤 것이 클라이언트 호환성에 더 위험한가?
- PATCH 요청에서 null 의미를 문서화해야 하는 이유는 무엇인가?

## 요약

요청/응답 DTO는 API의 외부 계약이며 내부 Entity와 분리되어야 한다. Validation, 민감정보 제거, 직렬화 형식, null 의미, 호환성 정책을 DTO 수준에서 명확히 관리해야 안정적인 API가 된다.

## 참고 출처

- https://jakarta.ee/specifications/bean-validation/3.0/ : 요청 DTO validation과 제약 annotation 개념을 반영했다.
- https://github.com/microsoft/api-guidelines/blob/vNext/azure/Guidelines.md : API schema 안정성과 request/response 계약 설계 원칙을 반영했다.
- https://google.aip.dev/122 : resource와 request/response field 설계, 호환성 관점을 반영했다.

## 자체 검수

이 유닛은 Request DTO, Response DTO, Bean Validation, Jackson 직렬화, null 의미, Entity 분리처럼 DTO 계약에 특화했다. 예시와 실수도 Entity 직접 입력/출력, enum 외부 노출, 필수 필드 추가 문제를 다루므로 상태 코드나 URI 문서와 다르다.
