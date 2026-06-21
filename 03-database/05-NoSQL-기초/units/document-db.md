# Document DB

## 학습 목표

- Document DB가 row 대신 document 단위로 데이터를 저장하고 조회한다는 점을 설명할 수 있다.
- embedded document, reference, flexible schema, document boundary, aggregate를 이해한다.
- 백엔드에서 document 모델이 적합한 데이터와 부적합한 데이터를 구분할 수 있다.

## 핵심 개념

Document DB는 JSON/BSON 같은 document 단위로 데이터를 저장한다. Document는 중첩 객체와 배열을 포함할 수 있어 하나의 aggregate를 자연스럽게 표현할 수 있다.

Document boundary는 중요하다. 함께 읽고 함께 변경되는 데이터는 같은 document에 넣기 좋다. 독립적으로 커지고 따로 조회되는 데이터는 reference로 분리하는 편이 낫다.

Flexible schema는 document마다 field가 조금씩 다를 수 있다는 뜻이다. 하지만 애플리케이션은 여전히 schema 기대를 가진다. version field나 validation을 두지 않으면 오래된 document와 새 document를 코드가 동시에 처리해야 한다.

## 동작 원리

Document DB는 document field에 index를 만들고 조건 검색을 수행한다. 중첩 field나 배열 field에도 index를 만들 수 있지만, multikey index는 크기와 중복 entry를 주의해야 한다.

Document 단위 원자성은 장점이다. 한 document 안의 여러 field 업데이트는 보통 원자적으로 처리된다. 여러 document를 함께 바꾸는 transaction은 지원하더라도 비용과 복잡도가 커질 수 있다.

Document가 너무 커지면 읽기/쓰기 비용이 증가한다. 자주 바뀌는 큰 배열을 한 document에 넣으면 update contention과 document growth 문제가 생긴다.

## 백엔드 실무 연결

상품 카탈로그의 카테고리별 속성은 document DB와 잘 맞는다. 의류는 size/material, 노트북은 cpu/ram/storage처럼 field가 다르기 때문이다.

게시글 댓글을 document 내부 배열로 넣는 것은 초기에 쉬워 보이지만 댓글이 무한히 늘어나는 서비스에서는 위험하다. 댓글은 별도 collection으로 분리하고 postId로 조회하는 편이 확장성에 좋다.

Document schema versioning은 운영에서 중요하다. API가 새 field를 기대하는데 과거 document에는 없을 수 있다. migration이나 read-time default 처리 정책이 필요하다.

## 예시

```json
{
  "productId": "p-100",
  "name": "Laptop",
  "attributes": {
    "cpu": "M3",
    "memoryGb": 16,
    "storageGb": 512
  },
  "schemaVersion": 2
}
```

카테고리별 속성은 `attributes` 안에 유연하게 둘 수 있고, `schemaVersion`으로 변환 정책을 관리할 수 있다.

## 흔한 실수

- 무한 증가하는 자식 목록을 embedded array로 둔다.
  ```json
  {"postId":1,"comments":[ "... 계속 증가 ..." ]}
  ```
- document version 없이 schema를 바꾼다.
  ```json
  {"name":"old product"}
  ```
- 관계가 많은 데이터를 모두 중첩한다.
  ```json
  {"user":{...},"orders":[...],"payments":[...],"reviews":[...]}
  ```

## 체크 질문

1. Document boundary는 어떤 기준으로 정하는가?
2. Embedded document가 reference보다 유리한 경우는 언제인가?
3. Flexible schema에서도 schema versioning이 필요한 이유는 무엇인가?
4. 무한히 커지는 배열이 document DB에서 위험한 이유는 무엇인가?

## 요약

Document DB는 중첩 구조를 document 단위로 저장하고 조회한다. 함께 읽고 함께 바뀌는 aggregate에는 강하지만, 무한 증가 자식 목록이나 관계가 복잡한 데이터에는 주의가 필요하다. 백엔드에서는 document boundary, schema version, index, document size를 함께 설계해야 한다.

## 참고 출처

- [MongoDB Documentation - Data Modeling](https://www.mongodb.com/docs/manual/data-modeling/): embedded/reference 모델링 기준을 반영했다.
- [MongoDB Documentation - Documents](https://www.mongodb.com/docs/manual/core/document/): document 구조와 BSON 표현을 반영했다.
- [Amazon DynamoDB Developer Guide - Data modeling](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-modeling-nosql.html): access pattern 기반 NoSQL modeling 관점을 반영했다.

## 자체 검수

이 유닛은 document boundary, embedded document, reference, flexible schema, schemaVersion, document size처럼 Document DB 전용 모델링 개념으로 구성했다. 예시도 상품 카탈로그 속성 document라 MongoDB 제품 설명 유닛과 구별된다.
