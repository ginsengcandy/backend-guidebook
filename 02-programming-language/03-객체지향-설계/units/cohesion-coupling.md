# 응집도와 결합도

## 학습 목표

- 응집도와 결합도가 모듈 내부 집중도와 모듈 간 의존 강도를 나타낸다는 점을 설명할 수 있다.
- 높은 응집도와 낮은 결합도가 변경과 테스트에 주는 효과를 이해한다.
- 백엔드 코드에서 package, class, service, adapter의 책임 배치를 응집도/결합도로 평가할 수 있다.

## 핵심 개념

응집도(cohesion)는 한 모듈 안의 요소들이 같은 목적을 위해 얼마나 밀접하게 모여 있는지를 나타낸다. `Order`가 주문 상태, 주문 라인, 주문 금액, 취소 규칙을 함께 다루는 것은 응집도가 높다. 반대로 주문, 이메일, 엑셀, 결제사 API, 통계를 한 class에 넣으면 응집도가 낮다.

결합도(coupling)는 한 모듈이 다른 모듈에 얼마나 의존하는지를 나타낸다. 구체 class, 내부 field, SQL schema, 외부 API DTO에 직접 의존할수록 결합도가 높아진다. 추상화된 interface, 안정적인 DTO, domain event를 통해 의존하면 결합을 낮출 수 있다.

응집도와 결합도는 함께 본다. 책임을 너무 잘게 쪼개면 class 수는 늘지만 서로 호출이 많아져 결합도가 증가할 수 있다. 반대로 결합을 줄이겠다고 모든 것을 한 class에 넣으면 응집도가 무너진다.

## 동작 원리

높은 응집도는 변경 범위를 좁힌다. 배송비 계산 규칙이 바뀌면 배송비 정책 class만 보면 되고, 주문 취소 규칙이 바뀌면 주문 상태 전이 method를 보면 된다. 관련 코드가 한곳에 모이면 이해와 테스트가 쉬워진다.

낮은 결합도는 변경 전파를 줄인다. 결제사 API request field가 바뀌어도 adapter 내부 변환만 수정하면 service와 domain은 유지된다. 반대로 service가 PG사 DTO를 직접 만들면 외부 API 변경이 domain use case로 전파된다.

Package 구조도 응집도와 결합도를 드러낸다. `controller`, `service`, `repository`만 기준으로 나누면 한 기능의 변경 파일이 여러 package에 흩어질 수 있다. 기능/도메인 기준 package는 관련 변경을 모으는 데 도움이 될 수 있다.

## 백엔드 실무 연결

`UserService`가 회원 가입, 로그인, 비밀번호 초기화, 관리자 엑셀 다운로드, 통계 집계를 모두 가지면 낮은 응집도다. 각 use case나 domain 책임을 나누면 테스트 fixture와 변경 범위가 작아진다.

결합도는 build dependency에도 나타난다. domain module이 infrastructure module을 import하면 방향이 뒤집힌다. domain은 repository interface나 port에만 의존하고 infrastructure가 이를 구현하게 하면 결합이 낮아진다.

ORM entity와 API response DTO를 같은 class로 쓰면 persistence schema와 외부 API 계약이 결합된다. DB column 변경이 API 변경으로 이어질 수 있으므로 DTO 변환 경계를 둔다.

## 예시

```java
// 결합도가 높은 코드: 도메인 서비스가 외부 API DTO에 직접 의존
PgApproveRequest request = new PgApproveRequest(order.getId(), order.getAmount());
pgClient.approve(request);

// 결합도를 낮춘 코드
paymentGateway.approve(PaymentCommand.from(order));
```

외부 API DTO는 adapter 안으로 숨기고, service는 도메인 언어인 `PaymentCommand`에 의존한다.

## 흔한 실수

- 낮은 결합도를 핑계로 책임을 지나치게 잘게 쪼갠다.
  ```java
  OrderValidator, OrderStatusChecker, OrderCancelTimeUpdater...
  ```
- Entity를 API DTO로 그대로 노출한다.
  ```java
  return ResponseEntity.ok(orderEntity);
  ```
- 공통 util에 도메인 규칙을 모은다.
  ```java
  OrderUtils.canCancel(order);
  ```

## 체크 질문

1. 응집도가 낮은 class는 변경 시 어떤 문제가 생기는가?
2. 구체 외부 API DTO에 의존하는 것은 어떤 결합을 만드는가?
3. 책임을 너무 잘게 쪼개면 결합도가 오히려 증가할 수 있는 이유는 무엇인가?
4. Entity와 API DTO를 분리하면 어떤 변경 전파를 줄일 수 있는가?

## 요약

응집도는 모듈 내부가 하나의 목적에 집중하는 정도이고, 결합도는 모듈 사이 의존 강도다. 좋은 설계는 관련 규칙을 모아 응집도를 높이고, 외부 세부사항과의 직접 의존을 줄여 결합도를 낮춘다. 백엔드에서는 도메인, DTO, adapter, module dependency에서 이 기준이 자주 드러난다.

## 참고 출처

- [Coupling - Wikipedia](https://en.wikipedia.org/wiki/Coupling_%28computer_programming%29): 모듈 간 의존 강도와 낮은 결합도의 유지보수 효과를 반영했다.
- [Cohesion - Wikipedia](https://en.wikipedia.org/wiki/Cohesion_%28computer_science%29): 모듈 내부 요소들이 같은 책임에 집중하는 정도를 반영했다.
- [Martin Fowler - Service Layer](https://martinfowler.com/eaaCatalog/serviceLayer.html): application boundary가 낮은 결합과 use case 조정에 기여하는 관점을 반영했다.

## 자체 검수

이 유닛은 cohesion, coupling, module dependency, DTO/entity separation, package structure처럼 응집도와 결합도 평가에 집중했다. 예시도 PG DTO 직접 의존을 줄이는 내용이라 DIP 유닛과 연결되지만 품질 척도 자체가 중심이다.
