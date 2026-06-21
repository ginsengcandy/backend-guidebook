# API 버저닝

## 학습 목표

API 버저닝이 클라이언트 호환성을 유지하면서 계약을 변경하는 전략임을 이해한다. URI version, header version, media type version, backward-compatible change, breaking change, deprecation policy를 백엔드 API 운영에 적용할 수 있어야 한다.

## 핵심 개념

API 버전은 외부 계약의 호환성 경계를 나타낸다. 필드 추가처럼 기존 클라이언트를 깨지 않는 변경은 같은 버전에서 가능하지만, 필드 삭제, 타입 변경, 의미 변경, 필수 요청 필드 추가는 breaking change가 될 수 있다.

URI versioning은 `/v1/orders`처럼 path에 버전을 넣는 방식이다. 눈에 잘 보이고 라우팅이 쉽지만, 리소스 식별자에 버전이 섞인다. Header versioning은 `Api-Version: 1` 또는 media type parameter로 버전을 전달해 URI를 유지하지만, 테스트와 캐시 설정이 복잡해질 수 있다.

Deprecation은 오래된 버전을 제거하기 전 사용자에게 알리는 과정이다. 문서, 응답 header, changelog, sunset date, migration guide를 제공해야 한다. 외부 파트너 API라면 제거 시점이 계약과 매출에 직접 영향을 준다.

호환 가능한 변경을 최대한 활용하면 버전 폭증을 줄일 수 있다. 응답 필드 추가, optional 요청 필드 추가, enum 값 추가는 클라이언트 구현에 따라 안전할 수 있지만, 엄격한 enum parser를 가진 클라이언트는 새 enum에도 깨질 수 있으므로 주의한다.

## 동작 원리

서버는 version 값을 route, handler, serializer, validation schema 중 하나 이상에 반영한다. `/v1/orders`와 `/v2/orders`를 별도 controller로 나눌 수도 있고, 같은 service를 쓰되 DTO mapper만 다르게 둘 수도 있다. 중요한 것은 버전별 응답 계약을 테스트로 고정하는 것이다.

Breaking change가 필요하면 새 버전을 열고 구버전은 일정 기간 유지한다. 내부 도메인 모델은 하나여도 외부 DTO는 버전별로 분리해 구버전 클라이언트에 필요한 필드를 계속 제공한다. DB 변경이 곧 API 변경이 되지 않도록 mapping 계층을 둔다.

Deprecation header와 Sunset header를 사용하면 클라이언트가 자동으로 경고를 수집할 수 있다. API gateway나 access log에서 구버전 호출량을 집계해 제거 가능 여부를 판단한다.

## 백엔드 실무 연결

모바일 앱은 사용자가 업데이트하지 않으면 오래된 API를 계속 호출한다. `v1` 응답의 `status`가 문자열이었는데 `v2`에서 객체로 바꾸고 싶다면, `v1`은 유지하면서 `v2`를 새로 제공해야 한다. 서버는 구버전 사용량을 로그로 추적하고, 최소 지원 앱 버전 정책과 함께 sunset을 공지한다.

Microsoft REST API Guidelines는 breaking change를 피하고 버전 정책을 명시하라고 권장한다. Google AIP도 API evolution과 compatibility를 중요하게 다룬다. 이 내용을 적용하면 API 리뷰에서 “이 변경이 기존 클라이언트 JSON parser를 깨뜨리는가”를 필수 질문으로 둔다.

Stripe API는 날짜 기반 버전과 changelog를 통해 계정별 API 버전 관리를 제공한다. 모든 서비스가 이 정도까지 필요하지는 않지만, 외부 파트너가 많은 API는 버전별 동작 고정과 migration guide가 큰 운영 자산이 된다.

## 예시

```http
GET /v1/orders/ord_123
```

```http
GET /orders/ord_123
Api-Version: 2026-06-01
```

```http
Deprecation: true
Sunset: Tue, 31 Dec 2027 23:59:59 GMT
Link: <https://api.example.com/docs/migrate-v2>; rel="deprecation"
```

## 흔한 실수

1. 응답 필드를 삭제하면서 버전을 올리지 않는다.

```json
// old
{"orderId":"123","status":"PAID"}
// new
{"id":"123","state":"PAID"}
```

기존 클라이언트가 파싱 실패한다. 새 버전 또는 호환 필드 유지가 필요하다.

2. 내부 DB 변경을 API breaking change로 전파한다.

컬럼명이 바뀌었다고 응답 필드명을 바꾸면 외부 계약이 흔들린다. DTO mapping으로 내부와 외부를 분리한다.

3. 버전 제거 시 사용량을 확인하지 않는다.

구버전 호출 고객이 남아 있으면 장애가 된다. access log와 API key별 호출량을 집계한다.

4. enum 값 추가를 무조건 안전하다고 본다.

엄격한 클라이언트는 모르는 enum에서 실패할 수 있다. unknown 처리 정책을 문서화한다.

## 체크 질문

- API에서 breaking change로 볼 수 있는 변경은 무엇인가?
- URI versioning과 header versioning의 장단점은 무엇인가?
- Deprecation과 Sunset 정보를 제공해야 하는 이유는 무엇인가?
- 응답 필드 추가가 항상 안전하지 않을 수 있는 이유는 무엇인가?

## 요약

API 버저닝은 외부 클라이언트와의 호환성을 관리하는 운영 전략이다. breaking change를 줄이고, 필요한 경우 새 버전을 열며, deprecation 기간과 사용량 관측을 통해 안전하게 이전시켜야 한다.

## 참고 출처

- https://github.com/microsoft/api-guidelines/blob/vNext/azure/Guidelines.md : breaking change 최소화와 API versioning 정책을 반영했다.
- https://google.aip.dev/180 : API compatibility와 evolution 원칙을 반영했다.
- https://docs.stripe.com/upgrades : API 버전 관리, changelog, migration 운영 사례를 반영했다.

## 자체 검수

이 유닛은 URI/header version, breaking change, backward compatibility, deprecation, Sunset header처럼 API 버저닝에 특화된 내용이다. 예시와 실수도 필드 삭제, DB 변경 전파, enum 추가, 구버전 사용량 관측을 다뤄 다른 REST 설계 유닛과 구분된다.
