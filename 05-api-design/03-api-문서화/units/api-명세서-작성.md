# API 명세서 작성

## 학습 목표

API 명세서가 endpoint 목록이 아니라 요청자와 구현자가 공유하는 행동 계약임을 이해한다. 목적, 인증, 권한, 파라미터, 요청/응답 schema, 상태 코드, 에러, 제약, 예외 상황을 빠짐없이 작성할 수 있어야 한다.

## 핵심 개념

명세서는 API가 어떤 문제를 해결하는지 먼저 설명해야 한다. endpoint path와 method만 나열하면 클라이언트는 언제 호출해야 하는지, 호출 전후 상태가 어떻게 바뀌는지 알기 어렵다. 주문 취소 API라면 취소 가능 상태와 환불 연계 여부가 포함되어야 한다.

입력 계약은 path variable, query parameter, header, request body로 나뉜다. 각 필드의 타입, 필수 여부, 길이, enum, 기본값, 형식, 예시를 적어야 한다. 특히 날짜/timezone과 금액 단위는 모호하면 장애로 이어진다.

응답 계약은 상태 코드별로 나눠야 한다. 성공 응답만 아니라 validation 실패, 인증 실패, 권한 부족, 리소스 없음, 상태 충돌을 문서화한다. 에러 코드와 field errors가 있으면 클라이언트가 화면 처리를 안정적으로 구현한다.

비기능 제약도 명세의 일부다. rate limit, idempotency key 필요 여부, timeout 기대값, pagination max size, 정렬 가능 필드, 캐시 정책, deprecation 상태가 클라이언트 동작에 영향을 준다.

## 동작 원리

좋은 명세서는 “요청 전제 조건, 요청 형식, 처리 결과, 실패 경우” 순서로 읽힌다. 구현자는 이 명세를 기준으로 controller, validation, service rule, exception handler를 만든다. 클라이언트는 같은 명세를 기준으로 request builder와 error handler를 만든다.

명세 작성은 일회성이 아니다. 변경이 생기면 changelog와 version을 갱신하고, breaking change인지 검토한다. OpenAPI spec과 사람이 읽는 설명 문서가 따로 있다면 둘의 차이를 줄이는 review 과정이 필요하다.

명세는 테스트로 고정할 수 있다. Spring REST Docs, contract test, OpenAPI response validation을 사용하면 문서와 실제 응답이 어긋나는 문제를 줄인다.

## 백엔드 실무 연결

프론트가 주문 취소 버튼을 만들 때 필요한 정보는 `POST /orders/{id}/cancellations` 하나가 아니다. 취소 가능한 상태, 실패 시 `ORDER_ALREADY_SHIPPED` 처리, 중복 클릭 idempotency, 성공 후 이동할 조회 API, 권한 조건이 모두 필요하다. 명세서가 이 흐름을 담아야 커뮤니케이션 비용이 줄어든다.

Google AIP와 Microsoft API Guidelines는 API 설계 문서에서 리소스, 메서드, 필드, 오류, 호환성을 일관되게 다루라고 권장한다. 이를 반영하면 명세서 템플릿에 “권한, 에러, 제한, 예시” 항목을 강제로 둔다.

실무 기술 블로그들에서 contract-first 또는 documentation-driven API 개발을 강조하는 이유도 같다. 문서가 구현 뒤 설명서가 아니라 병렬 개발의 기준이 되면 프론트/백엔드 병목이 줄어든다.

## 예시

```markdown
POST /orders/{orderId}/cancellations

목적: 배송 전 주문 취소 요청을 생성한다.
권한: 주문 소유자 또는 ORDER_CANCEL authority.
Idempotency-Key: 필수.
성공: 201 Created, cancellationId 반환.
실패:
- 400 VALIDATION_FAILED
- 401 UNAUTHENTICATED
- 403 ACCESS_DENIED
- 404 ORDER_NOT_FOUND
- 409 ORDER_ALREADY_SHIPPED
```

## 흔한 실수

1. 성공 응답만 적는다.

클라이언트는 실패 UX를 추측해야 한다. 주요 4xx/5xx와 error code를 포함한다.

2. 필드 단위를 생략한다.

```json
{"amount": 1000}
```

원인지 달러인지, 세금 포함인지 모호하다. 통화와 단위를 문서화한다.

3. 권한 조건을 빼놓는다.

개발 중 403이 갑자기 발생하고 프론트는 원인을 모른다. role, scope, resource ownership을 명시한다.

4. 변경 이력을 남기지 않는다.

어느 시점에 필드가 추가/변경됐는지 추적할 수 없다. changelog와 버전을 관리한다.

## 체크 질문

- API 명세서에 성공 응답 외 실패 응답을 포함해야 하는 이유는 무엇인가?
- 날짜, 금액, enum 같은 필드는 어떤 세부 정보를 적어야 하는가?
- 권한 조건이 명세에 빠지면 협업에서 어떤 문제가 생기는가?
- 문서와 실제 구현의 차이를 줄이는 테스트 방법은 무엇인가?

## 요약

API 명세서는 endpoint, 입력, 출력, 에러, 권한, 제약, 변경 이력을 담은 실행 계약이다. 좋은 명세는 구현과 클라이언트 개발을 동시에 이끌고, 테스트로 실제 동작과 계속 동기화된다.

## 참고 출처

- https://google.aip.dev/general : API 설계 문서에서 리소스, 필드, 메서드 일관성을 유지하는 원칙을 반영했다.
- https://github.com/microsoft/api-guidelines/blob/vNext/azure/Guidelines.md : API 계약, 오류, 버전, 호환성 작성 기준을 반영했다.
- https://docs.spring.io/spring-restdocs/docs/current/reference/htmlsingle/ : 테스트 기반 API 문서화로 명세와 구현을 맞추는 방식을 반영했다.

## 자체 검수

이 유닛은 명세서 항목, 권한 조건, 실패 응답, 비기능 제약, 변경 이력처럼 문서 작성 절차에 특화했다. 예시와 실수도 주문 취소 명세, 금액 단위, 권한 누락, changelog 누락을 다뤄 OpenAPI 도구 유닛과 다르다.
