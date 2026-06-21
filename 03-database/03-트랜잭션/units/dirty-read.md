# Dirty Read

## 학습 목표

- Dirty read가 다른 트랜잭션의 commit되지 않은 변경을 읽는 현상임을 설명할 수 있다.
- READ UNCOMMITTED와 dirty read의 관계를 이해한다.
- 백엔드에서 미확정 결제/재고/포인트 값을 읽는 것이 왜 위험한지 설명할 수 있다.

## 핵심 개념

Dirty read는 아직 commit되지 않은 다른 트랜잭션의 변경을 읽는 현상이다. 그 변경이 나중에 rollback되면, 읽은 쪽은 실제로 존재하지 않았던 값을 기반으로 판단한 셈이 된다.

예를 들어 트랜잭션 A가 계좌 잔액을 100만 원에서 10만 원으로 바꿨지만 아직 commit하지 않았다. 트랜잭션 B가 그 10만 원을 읽고 대출 한도를 줄였다. 이후 A가 rollback하면 DB의 잔액은 다시 100만 원인데 B는 잘못된 미확정 값을 사용한 것이다.

PostgreSQL 문서는 SQL 표준의 READ UNCOMMITTED 수준을 설명하지만 PostgreSQL에서는 READ UNCOMMITTED가 READ COMMITTED처럼 동작해 dirty read를 허용하지 않는다고 정리한다. 반면 격리 수준 개념 자체를 이해하려면 dirty read를 "commit 전 변경 관찰"로 알아야 한다.

## 동작 원리

Dirty read는 읽는 트랜잭션이 쓰는 트랜잭션의 commit 여부를 기다리지 않고 변경된 버전을 볼 때 발생한다. 이는 빠른 읽기를 제공할 수 있지만 rollback 가능성을 무시한다.

READ COMMITTED 이상에서는 dirty read를 막는다. 다른 트랜잭션이 commit하기 전까지 읽는 쪽은 이전 committed version을 보거나 lock 대기를 할 수 있다. MVCC 기반 DB에서는 committed snapshot을 제공해 dirty read를 피한다.

Dirty read는 단순 조회보다 후속 의사결정이 있을 때 더 위험하다. 미확정 재고를 보고 주문을 받거나, 미확정 결제 상태를 보고 배송을 시작하면 rollback 이후 보상 처리가 복잡해진다.

## 백엔드 실무 연결

결제 상태는 dirty read를 허용하면 안 된다. 결제 승인 트랜잭션이 아직 commit되지 않았는데 배송 시스템이 "PAID"를 읽으면, 이후 rollback 시 배송이 잘못 시작될 수 있다.

재고 조회도 마찬가지다. 재고 차감이 commit되기 전 값을 다른 요청이 읽고 의사결정하면 재고 부족/초과 판매 판단이 흔들린다.

대부분의 운영 RDB 기본 isolation은 dirty read를 막는다. 따라서 실제 장애에서는 dirty read보다 non-repeatable read, lost update, stale read, read replica lag가 더 자주 문제가 된다. 그래도 dirty read 개념은 "미확정 상태를 읽지 않는다"는 원칙을 이해하는 데 중요하다.

## 예시

```sql
-- Transaction A
BEGIN;
UPDATE payments SET status = 'PAID' WHERE payment_id = 1;
-- 아직 COMMIT하지 않음

-- Transaction B가 이 미확정 값을 읽는다면 dirty read
SELECT status FROM payments WHERE payment_id = 1;

-- Transaction A
ROLLBACK;
```

B가 `PAID`를 보고 배송을 시작했다면 A의 rollback 이후 데이터와 현실이 어긋난다.

## 흔한 실수

- `READ UNCOMMITTED`를 단순히 빠른 조회 옵션으로 생각한다.
  ```sql
  SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;
  ```
- 미확정 상태를 기반으로 외부 side effect를 실행한다.
  ```java
  if (payment.status() == PAID) shippingClient.start(orderId);
  ```
- Dirty read와 read replica lag를 혼동한다.
  ```text
  replica에서 예전 committed 값을 읽는 것은 dirty read가 아니다.
  ```

## 체크 질문

1. Dirty read에서 "dirty"한 값은 어떤 상태의 값인가?
2. Dirty read가 rollback과 만나면 어떤 정합성 문제가 생기는가?
3. READ COMMITTED가 dirty read를 막는 방식은 무엇인가?
4. Dirty read와 replica lag는 왜 다른 현상인가?

## 요약

Dirty read는 commit되지 않은 변경을 다른 트랜잭션이 읽는 현상이다. rollback될 수 있는 값을 기반으로 결제, 배송, 재고 같은 의사결정을 하면 실제 DB 상태와 외부 side effect가 어긋난다. 대부분의 운영 DB 기본 설정은 dirty read를 막지만, 개념상 미확정 상태를 읽지 않는 원칙은 중요하다.

## 참고 출처

- [PostgreSQL Documentation - Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html): dirty read 정의와 PostgreSQL isolation level별 허용 여부를 반영했다.
- [MySQL 8.4 Reference Manual - InnoDB Transaction Isolation Levels](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html): READ UNCOMMITTED/READ COMMITTED 격리 수준 설명을 반영했다.
- [Isolation (database systems) - Wikipedia](https://en.wikipedia.org/wiki/Isolation_%28database_systems%29): dirty read를 동시성 이상 현상 중 하나로 설명하는 배경을 반영했다.

## 자체 검수

이 유닛은 dirty read, uncommitted change, rollback, READ UNCOMMITTED, READ COMMITTED처럼 dirty read 전용 개념으로 작성했다. 예시도 미확정 결제 상태를 읽고 배송을 시작하는 문제라 다른 읽기 이상 현상과 구별된다.
