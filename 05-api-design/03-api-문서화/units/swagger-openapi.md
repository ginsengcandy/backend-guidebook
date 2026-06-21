# Swagger/OpenAPI

## 학습 목표

OpenAPI가 HTTP API의 경로, 메서드, 파라미터, 요청/응답 schema, 인증, 에러를 기계 판독 가능한 형식으로 정의하는 명세임을 이해한다. Swagger UI, OpenAPI Generator, schema component, security scheme, contract test 활용을 설명할 수 있어야 한다.

## 핵심 개념

OpenAPI Specification은 REST-like HTTP API를 기술하는 표준 형식이다. `paths`는 endpoint와 method를, `components.schemas`는 재사용 가능한 DTO schema를, `parameters`와 `requestBody`는 입력을, `responses`는 상태 코드별 응답을 정의한다.

Swagger UI는 OpenAPI 문서를 사람이 읽고 호출해 볼 수 있는 웹 UI로 렌더링한다. 하지만 UI는 명세의 표현일 뿐이며 핵심은 YAML/JSON spec 자체다. spec이 부정확하면 예쁜 UI도 잘못된 계약을 보여준다.

Security scheme은 API 인증 방식을 문서화한다. bearer JWT, API key, OAuth2 authorization code flow를 명세에 넣으면 클라이언트 생성기와 테스트 도구가 인증 요구사항을 이해할 수 있다.

Code generation은 OpenAPI에서 client SDK, server stub, type definition을 생성하는 방식이다. 생산성을 높이지만, spec 품질이 낮으면 잘못된 타입과 예외 처리가 퍼진다. generator 결과를 맹신하지 말고 lint와 contract test를 붙인다.

## 동작 원리

Spring Boot에서는 springdoc-openapi 같은 라이브러리가 controller annotation, request/response DTO, validation metadata를 읽어 OpenAPI 문서를 생성한다. 수동 spec-first 방식은 YAML을 먼저 작성하고 서버 구현이 이를 만족하는지 테스트한다.

OpenAPI schema는 JSON Schema 방식을 바탕으로 type, format, required, enum, oneOf/allOf 등을 표현한다. `nullable`, `additionalProperties`, date-time format 같은 세부 표현이 클라이언트 타입 생성에 영향을 준다.

CI에서는 OpenAPI diff 도구로 breaking change를 감지할 수 있다. response field 삭제, required request field 추가, status code 제거 같은 변경은 자동으로 PR에서 실패시키는 정책을 둘 수 있다.

## 백엔드 실무 연결

프론트엔드가 백엔드 구현 완료를 기다리지 않고 mock server로 개발하려면 OpenAPI spec이 먼저 안정되어야 한다. 주문 생성 API의 request schema, 201 response, 400 validation error, 409 conflict error를 spec에 넣으면 프론트는 실제 서버 없이도 폼과 에러 처리를 개발할 수 있다.

OpenAPI 공식 문서는 paths, components, security, schema 구조를 정의한다. Swagger 도구 생태계는 UI, editor, generator를 제공한다. 실무에서는 문서 페이지 제공에 그치지 않고, spec lint, diff, generated client 검증을 CI에 넣는다.

GitHub, Stripe 같은 공개 API는 schema와 예시, changelog를 함께 관리한다. 내부 API도 소비자가 많아지면 동일하게 spec 안정성과 변경 공지가 중요해진다.

## 예시

```yaml
paths:
  /orders:
    post:
      summary: Create order
      security:
        - bearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateOrderRequest'
      responses:
        '201':
          description: Created
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/OrderResponse'
```

## 흔한 실수

1. 200 응답만 문서화한다.

400, 401, 403, 409, 500이 빠지면 클라이언트 에러 처리가 추측이 된다. 상태 코드별 응답 schema를 넣는다.

2. 실제 validation과 OpenAPI required가 다르다.

클라이언트는 필수라 알고 보내지만 서버는 optional로 처리하거나 반대가 된다. DTO validation과 spec 생성을 검증한다.

3. 인증 scheme을 문서화하지 않는다.

Swagger UI에서 테스트가 어렵고 client generator가 인증 hook을 만들지 못한다. bearerAuth 같은 scheme을 정의한다.

4. Generated client를 검토 없이 배포한다.

nullable과 enum 처리가 기대와 다를 수 있다. 생성 결과를 테스트하고 버전 고정한다.

## 체크 질문

- OpenAPI의 `paths`와 `components.schemas`는 각각 무엇을 표현하는가?
- Swagger UI와 OpenAPI spec은 어떤 관계인가?
- OpenAPI diff를 CI에 넣으면 어떤 변경을 조기에 잡을 수 있는가?
- Security scheme을 명세에 포함해야 하는 이유는 무엇인가?

## 요약

OpenAPI는 API 계약을 기계가 읽을 수 있게 정의하는 표준이며 Swagger UI는 그 표현 도구다. 경로, schema, 응답 코드, 인증, 예시를 정확히 관리하고 diff/lint/test에 연결해야 문서가 협업 계약으로 작동한다.

## 참고 출처

- https://spec.openapis.org/oas/latest.html : OpenAPI paths, components, schema, security 구조를 반영했다.
- https://swagger.io/tools/swagger-ui/ : Swagger UI가 OpenAPI 명세를 렌더링하고 테스트 UI를 제공하는 방식을 반영했다.
- https://openapi-generator.tech/ : OpenAPI 기반 client/server code generation 활용과 주의점을 반영했다.

## 자체 검수

이 유닛은 OpenAPI paths, components, schema, Swagger UI, security scheme, code generation처럼 Swagger/OpenAPI에 특화했다. 예시와 실수도 spec required 불일치, 인증 scheme 누락, generated client 검토 문제를 다뤄 일반 명세서 작성 유닛과 구별된다.
