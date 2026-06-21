# MongoDB

## 학습 목표

- MongoDB가 JSON-like document를 collection에 저장하는 document database임을 설명할 수 있다.
- BSON, document, collection, embedded document, index, replica set, transaction을 이해한다.
- 백엔드에서 유연한 schema와 중첩 데이터를 사용할 때의 장단점을 판단할 수 있다.

## 핵심 개념

MongoDB는 document database다. 데이터는 collection 안의 BSON document로 저장된다. BSON은 JSON과 비슷하지만 날짜, ObjectId, binary 같은 타입을 지원하는 binary representation이다.

Document는 중첩 객체와 배열을 포함할 수 있다. 주문 document 안에 배송 주소나 주문 라인을 embedded document로 넣을 수 있다. 관련 데이터를 함께 읽는 패턴에는 유리하지만, 중첩 배열이 커지면 document 크기와 update 비용이 문제가 된다.

MongoDB는 schema-less가 아니라 flexible schema에 가깝다. Collection 안 document들이 완전히 같은 field를 가질 필요는 없지만, 애플리케이션은 어떤 field가 존재할 수 있는지 알고 있어야 한다. JSON Schema validation을 둘 수도 있다.

## 동작 원리

MongoDB 쿼리는 field 조건으로 document를 찾고, index를 사용할 수 있다. 단일 field index, compound index, multikey index가 있으며, 배열 field 인덱싱은 결과와 크기를 주의해야 한다.

Replica set은 primary와 secondary로 구성되어 high availability와 replication을 제공한다. Write concern과 read concern 설정에 따라 쓰기 확인 수준과 읽기 일관성 의미가 달라진다.

MongoDB는 multi-document transaction도 지원하지만, document model의 장점은 관련 데이터를 한 document 안에서 원자적으로 갱신할 수 있다는 점이다. 모든 관계를 transaction으로 해결하려 하면 RDB와 다르지 않은 복잡성이 생긴다.

## 백엔드 실무 연결

상품 상세 페이지처럼 속성 종류가 카테고리마다 크게 다른 데이터는 document model이 편할 수 있다. 전자제품, 의류, 식품의 속성 schema가 다르면 RDB의 넓은 sparse table보다 document가 자연스러울 수 있다.

주문과 주문 라인은 함께 읽히지만 라인 수가 무한히 커지지 않는다면 embedded array가 가능하다. 반대로 댓글처럼 계속 늘어나는 배열을 게시글 document에 계속 넣으면 document growth와 hot document 문제가 생길 수 있다.

MongoDB에서도 인덱스 설계는 중요하다. flexible schema라고 해서 query pattern 없이 저장하면 collection scan과 memory pressure가 생긴다.

## 예시

```javascript
db.products.insertOne({
  sku: "keyboard-001",
  name: "Mechanical Keyboard",
  attributes: {
    switchType: "brown",
    layout: "tenkeyless"
  },
  tags: ["keyboard", "input-device"]
})

db.products.createIndex({ sku: 1 }, { unique: true })
```

카테고리별 속성은 중첩 document로 표현하고, SKU는 unique index로 중복을 막는다.

## 흔한 실수

- Flexible schema를 schema 없음으로 오해한다.
  ```javascript
  { price: "1000" }
  { price: 1000 }
  ```
- 무한히 커지는 배열을 한 document에 둔다.
  ```javascript
  { postId: 1, comments: [/* 계속 증가 */] }
  ```
- MongoDB라서 인덱스가 필요 없다고 생각한다.
  ```javascript
  db.orders.find({ userId: 10, createdAt: { $gte: start } })
  ```

## 체크 질문

1. BSON document와 RDB row는 데이터 표현에서 어떤 차이가 있는가?
2. Embedded document가 유리한 조회 패턴은 무엇인가?
3. Flexible schema를 사용할 때 애플리케이션 validation이 중요한 이유는 무엇인가?
4. Replica set의 write concern은 어떤 운영 의미를 가지는가?

## 요약

MongoDB는 BSON document를 collection에 저장하는 document database다. 중첩 데이터와 유연한 field 구조가 장점이지만, document 크기, 배열 증가, 인덱스, write/read concern을 설계해야 한다. 백엔드에서는 함께 읽고 함께 변경되는 데이터를 document로 묶고, 관계와 무한 증가 데이터는 분리한다.

## 참고 출처

- [MongoDB Documentation - Documents](https://www.mongodb.com/docs/manual/core/document/): BSON document와 field/value 구조를 반영했다.
- [MongoDB Documentation - Data Modeling](https://www.mongodb.com/docs/manual/data-modeling/): embedded/reference 모델링 기준을 반영했다.
- [MongoDB Documentation - Indexes](https://www.mongodb.com/docs/manual/indexes/): MongoDB index 종류와 쿼리 성능 관계를 반영했다.

## 자체 검수

이 유닛은 MongoDB, BSON, document, collection, embedded document, replica set, write concern처럼 MongoDB 전용 개념으로 구성했다. 예시도 상품 속성 document와 SKU unique index라 Redis나 RDB 선택 기준 유닛에 그대로 붙일 수 없다.
