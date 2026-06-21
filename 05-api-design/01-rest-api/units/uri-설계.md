# URI 설계

## 학습 목표

URI가 리소스를 안정적으로 식별하는 외부 계약이라는 점을 이해한다. Path, query parameter, path variable, trailing slash, kebab-case, 계층 구조, 필터 조건 배치를 백엔드 API 설계 기준으로 설명할 수 있어야 한다.

## 핵심 개념

URI path는 리소스의 계층적 식별에 사용한다. `/users/{userId}/orders/{orderId}`는 특정 사용자의 특정 주문처럼 소유 관계나 탐색 맥락을 표현한다. 하지만 계층이 너무 깊으면 리소스 이동과 재사용이 어려워지므로 `/orders/{orderId}`와 권한 검사로 충분한지 따져야 한다.

Query parameter는 collection 조회의 필터, 정렬, 페이징, projection 옵션에 적합하다. `/orders?status=PAID&from=2026-01-01&size=20`처럼 결과 집합을 좁히는 조건을 표현한다. 단일 리소스 식별에 query를 남발하면 cache key와 문서화가 혼란스러워진다.

URI는 소문자와 하이픈을 일관되게 쓰는 편이 읽기 좋다. `/order-items`는 `/orderItems`보다 URL 환경에서 자연스럽고, 대소문자 차이로 다른 리소스가 되는 혼란을 줄인다. 단, 기존 API와 조직 표준이 있다면 일관성이 우선이다.

버전, locale, tenant 같은 cross-cutting 정보는 path, header, host, query 중 하나로 정책을 정해야 한다. 예를 들어 `/v1/orders`는 버전이 눈에 잘 보이지만 URI가 늘어나고, header versioning은 URI를 깨끗하게 유지하지만 캐시와 테스트가 복잡해질 수 있다.

## 동작 원리

라우터는 method와 path pattern을 기준으로 handler를 찾는다. path variable은 리소스 식별자 역할을 하고, query parameter는 handler 내부 검색 조건으로 바인딩된다. 같은 정보를 path와 query에 동시에 넣으면 어떤 값이 우선인지 불명확해진다.

URI 설계는 캐시와 로그에도 영향을 준다. `/orders/123`은 특정 리소스 조회 로그로 쉽게 집계되지만, `/getOrder?id=123`은 동사 endpoint와 query 값에 의미가 흩어진다. API gateway rate limit이나 WAF rule도 path pattern을 기준으로 잡는 경우가 많다.

URL 인코딩도 고려해야 한다. 검색어에 공백, 슬래시, 한글이 들어가면 query parameter 인코딩이 필요하다. path segment에 사용자 입력 문자열을 그대로 넣으면 slash나 reserved character 때문에 라우팅 문제가 생길 수 있어 안정적인 id를 쓰는 편이 낫다.

## 백엔드 실무 연결

주문 상세는 `/orders/{orderId}`로 두고, 사용자의 주문 목록은 `/me/orders` 또는 `/users/{userId}/orders`로 둔다. 외부 사용자가 임의 userId를 넣는 API보다 `/me` alias를 제공하면 현재 principal 기준 권한 검사가 단순해지고 IDOR 위험도 줄어든다.

Zalando RESTful API Guidelines는 URL에 kebab-case를 쓰고, query parameter로 필터와 페이징을 표현하는 등 일관된 스타일을 강조한다. Microsoft 가이드도 path는 리소스, query는 검색/필터 옵션에 쓰는 방향을 권장한다.

실무에서는 URI 변경이 모바일 앱 업데이트 주기와 맞물린다. 한번 배포된 URI는 오래 살아남으므로, `/newOrderList2` 같은 임시 이름은 기술 부채가 된다. 실험 기능은 query option이나 별도 beta path로 제한하고 제거 계획을 문서화한다.

## 예시

```http
GET /orders/ord_123
GET /orders?status=PAID&sort=-createdAt&page=0&size=20
GET /me/orders?from=2026-01-01&to=2026-01-31
POST /orders/ord_123/cancellations
```

## 흔한 실수

1. query parameter로 단일 리소스를 식별한다.

```http
GET /orders?id=123
```

목록 필터와 단일 조회가 섞인다. 특정 주문은 `/orders/123`으로 둔다.

2. path 계층을 과도하게 깊게 만든다.

```http
GET /users/1/shops/2/orders/3/items/4/reviews/5
```

권한과 소유 관계 검사가 URI에 과하게 묻어난다. 독립 식별 가능한 리소스는 짧은 path와 서버 측 권한 검사로 단순화한다.

3. 대소문자와 구분자를 섞는다.

```http
GET /OrderItems
GET /order_items
GET /order-items
```

클라이언트와 문서가 혼란스러워진다. 하나의 네이밍 규칙을 정한다.

4. 사용자 입력 문자열을 path segment에 그대로 둔다.

```http
GET /search/남성/상의
```

슬래시와 인코딩 문제를 만든다. 검색어는 query parameter로 보낸다.

## 체크 질문

- Path variable과 query parameter는 각각 어떤 정보에 적합한가?
- URI 계층이 너무 깊으면 어떤 유지보수 문제가 생기는가?
- `/me/orders` 같은 alias가 보안과 사용성에 주는 장점은 무엇인가?
- URI 네이밍 규칙을 일관되게 유지해야 하는 이유는 무엇인가?

## 요약

URI는 리소스를 식별하는 장기 계약이므로 path와 query의 역할을 분리하고, 명사형 소문자 path, 적절한 계층 깊이, 안정적인 식별자를 사용해야 한다. 검색과 정렬은 query parameter로, 단일 리소스 식별은 path로 표현하는 것이 기본이다.

## 참고 출처

- https://www.rfc-editor.org/rfc/rfc3986 : URI 구조, path/query, reserved character와 인코딩 개념을 반영했다.
- https://opensource.zalando.com/restful-api-guidelines/ : URL 네이밍, query parameter, 일관성 원칙을 반영했다.
- https://github.com/microsoft/api-guidelines/blob/vNext/azure/Guidelines.md : resource path와 query option 설계 기준을 반영했다.

## 자체 검수

이 유닛은 path, query parameter, path variable, URI encoding, kebab-case, 계층 깊이처럼 URI 구조에 특화했다. 예시와 실수도 단일 리소스 query 식별, 깊은 path, 네이밍 혼합, 검색어 path 문제에 집중되어 HTTP method 유닛과 겹치지 않는다.
