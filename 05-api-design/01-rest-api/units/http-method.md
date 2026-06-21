# HTTP Method

## 학습 목표

HTTP method가 요청의 의도를 표현하며 safe, idempotent, cacheable 속성과 연결된다는 점을 이해한다. GET, POST, PUT, PATCH, DELETE를 백엔드 API에서 언제 사용하고, 중복 요청과 재시도에서 어떤 차이를 만드는지 설명할 수 있어야 한다.

## 핵심 개념

GET은 리소스 표현 조회에 사용하며 safe method다. Safe는 서버 상태를 의도적으로 변경하지 않는다는 뜻이다. 로그 기록이나 조회수 증가 같은 부수 효과가 있을 수 있지만, 클라이언트가 상태 변경을 기대하고 보내는 요청은 아니다.

POST는 새 하위 리소스 생성이나 처리 명령에 사용한다. `POST /orders`는 주문 생성, `POST /payments/{id}/captures`는 결제 승인 생성처럼 사용할 수 있다. POST는 기본적으로 idempotent하지 않으므로 네트워크 재시도 시 중복 생성 위험이 있다.

PUT은 대상 리소스를 전체 교체하는 의미에 가깝고 idempotent하다. 같은 `PUT /users/1/profile` 요청을 여러 번 보내도 최종 상태는 같다. PATCH는 리소스 일부 변경에 사용하며, patch 문서의 의미에 따라 idempotent할 수도 있고 아닐 수도 있다.

DELETE는 대상 리소스 삭제를 요청하며 idempotent로 분류된다. 이미 삭제된 리소스에 다시 DELETE가 오면 최종 상태는 삭제 상태로 같다. 응답은 정책에 따라 204, 404, 410을 선택할 수 있지만, 재시도 안정성을 고려해 결정한다.

## 동작 원리

서버는 method와 URI를 함께 보고 route handler를 선택한다. 같은 `/orders/{id}`라도 GET은 조회, PATCH는 일부 수정, DELETE는 삭제로 다른 handler에 연결된다. API gateway, cache, client library도 method 속성을 바탕으로 캐시와 재시도 정책을 결정할 수 있다.

Idempotency는 장애 상황에서 중요하다. 클라이언트가 timeout을 받았을 때 서버에서 주문 생성이 성공했는지 실패했는지 모를 수 있다. POST 생성 API에 idempotency key를 붙이면 같은 key의 재시도 요청을 같은 결과로 묶어 중복 생성을 막는다.

PUT과 PATCH의 차이는 validation에도 영향을 준다. PUT은 전체 표현 교체이므로 누락 필드를 삭제 또는 기본값 처리할지 정해야 한다. PATCH는 변경할 필드만 보내므로 null이 “값을 null로 바꿈”인지 “변경하지 않음”인지 JSON Merge Patch 같은 규칙이 필요하다.

## 백엔드 실무 연결

결제 승인 API는 절대 중복 실행되면 안 된다. `POST /payments/{id}/captures`를 쓰더라도 `Idempotency-Key`를 요구하고, 같은 key와 payment id 조합은 같은 승인 결과를 반환하도록 설계한다. Stripe API는 idempotency key를 POST 재시도 안전장치로 적극 사용한다.

RFC 9110은 method의 safe/idempotent 속성을 정의한다. Microsoft REST API Guidelines도 GET/PUT/PATCH/DELETE의 표준 의미를 유지하라고 권장한다. 이 내용을 적용하면 API 문서에 “이 POST는 중복 호출 시 어떻게 동작하는가”를 명시한다.

프록시와 캐시는 GET을 특별하게 취급한다. GET에 body를 넣어 검색 조건을 보내면 일부 client/proxy가 body를 무시하거나 캐시 key가 불명확해질 수 있다. 복잡한 검색은 query parameter, POST search resource, 또는 명시적 검색 endpoint로 설계한다.

## 예시

```http
GET /orders/123
```

```http
POST /orders
Idempotency-Key: 6f0f3d91-1b1c-4d7b-8d33-20d1e8c48c7a
Content-Type: application/json

{"items":[{"productId":10,"quantity":1}]}
```

```http
PATCH /orders/123/shipping-address
Content-Type: application/merge-patch+json

{"detail":"Apt 1201"}
```

## 흔한 실수

1. GET으로 상태를 변경한다.

```http
GET /orders/123/cancel
```

브라우저 prefetch, crawler, cache가 의도치 않게 호출할 수 있다. 상태 변경은 POST/PATCH/DELETE를 사용한다.

2. POST 재시도 중복을 고려하지 않는다.

```java
@PostMapping("/orders")
public OrderResponse create(@RequestBody CreateOrderRequest request) {
    return orderService.create(request);
}
```

timeout 후 클라이언트 재시도로 주문이 두 번 생길 수 있다. idempotency key나 client-generated id를 검토한다.

3. PATCH null 의미를 정의하지 않는다.

```json
{"phone": null}
```

전화번호 삭제인지 변경 없음인지 모호하다. JSON Merge Patch, JSON Patch, 필드별 update DTO 규칙을 문서화한다.

4. DELETE 재호출 응답 정책을 문서화하지 않는다.

클라이언트 재시도 로직이 404를 실패로 볼지 성공으로 볼지 헷갈린다. 삭제 후 재호출 응답을 API 계약에 명시한다.

## 체크 질문

- Safe method와 idempotent method는 어떻게 다른가?
- POST 생성 API에 idempotency key가 필요한 대표 상황은 무엇인가?
- PUT과 PATCH는 부분 수정과 전체 교체 관점에서 어떻게 다른가?
- GET 요청으로 상태 변경을 하면 어떤 인프라 문제가 생길 수 있는가?

## 요약

HTTP method는 API 동작의 의미와 재시도 안전성을 결정한다. GET은 조회, POST는 생성/처리, PUT은 전체 교체, PATCH는 부분 변경, DELETE는 삭제라는 의미를 지키고, POST 중복 실행에는 idempotency 전략을 붙여야 한다.

## 참고 출처

- https://www.rfc-editor.org/rfc/rfc9110 : HTTP method의 safe, idempotent, GET/POST/PUT/DELETE 의미를 반영했다.
- https://www.rfc-editor.org/rfc/rfc5789 : PATCH method의 부분 변경 의미와 고려사항을 반영했다.
- https://docs.stripe.com/api/idempotent_requests : POST 재시도에서 idempotency key를 사용하는 실무 사례를 반영했다.

## 자체 검수

이 유닛은 GET/POST/PUT/PATCH/DELETE, safe, idempotent, idempotency key, JSON Merge Patch처럼 HTTP method 의미에 특화했다. 예시와 실수도 GET 상태 변경, POST 중복 생성, PATCH null 의미, DELETE 재시도 응답에 집중되어 리소스 설계 문서와 다르다.
