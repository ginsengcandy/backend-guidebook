# ACID

## 학습 목표

- Atomicity, Consistency, Isolation, Durability가 각각 어떤 실패와 동시성 문제를 다루는지 설명할 수 있다.
- ACID가 단순히 "안전한 DB"라는 말이 아니라 transaction boundary와 storage/logging/concurrency control의 조합임을 이해한다.
- 백엔드 주문, 결제, 재고, 포인트 처리에서 ACID 성질을 요구사항으로 분해할 수 있다.

## 핵심 개념

ACID는 트랜잭션이 가져야 하는 네 가지 성질이다. Atomicity는 트랜잭션 안의 작업이 모두 반영되거나 모두 취소되어야 한다는 성질이다. 주문 생성에서 주문 행만 저장되고 주문 라인이 빠지면 원자성이 깨진다.

Consistency는 트랜잭션이 DB를 유효한 상태에서 또 다른 유효한 상태로 옮겨야 한다는 성질이다. 여기서 유효한 상태는 primary key, foreign key, unique, check constraint 같은 DB 규칙과 애플리케이션 도메인 규칙을 포함한다.

Isolation은 동시에 실행되는 트랜잭션들이 서로의 중간 상태를 부적절하게 보지 않도록 하는 성질이다. 격리 수준에 따라 dirty read, non-repeatable read, phantom read, lost update 같은 현상의 허용 여부가 달라진다.

Durability는 commit된 결과가 장애 이후에도 보존되어야 한다는 성질이다. DB는 write-ahead log, flush, replication 같은 기술로 durability를 구현한다. commit 응답을 받았는데 전원 장애 후 데이터가 사라진다면 durability가 깨진 것이다.

## 동작 원리

Atomicity는 undo 정보나 MVCC version, transaction log를 통해 구현된다. 트랜잭션 중간에 오류가 나면 DB는 이미 수행한 변경을 rollback할 수 있어야 한다.

Consistency는 DB 혼자 전부 보장하지 않는다. DB constraint는 "재고는 0 이상", "이메일은 중복 불가" 같은 구조적 규칙을 강제할 수 있지만, "VIP 고객에게만 이 쿠폰을 적용" 같은 정책은 애플리케이션 로직과 transaction boundary가 함께 지킨다.

Isolation은 lock 또는 MVCC로 구현된다. PostgreSQL은 MVCC 기반으로 읽기와 쓰기의 간섭을 줄이고, MySQL InnoDB도 consistent read와 locking read를 제공한다. 하지만 isolation level에 따라 보이는 데이터와 충돌 처리 방식이 다르다.

Durability는 commit 시점과 디스크 flush 정책에 좌우된다. 성능을 위해 commit을 빠르게 응답하는 설정은 장애 시 손실 가능성과 trade-off를 만들 수 있다. 운영에서는 DB durability 설정을 기본값으로만 믿지 말고 요구사항과 맞춰야 한다.

## 백엔드 실무 연결

결제 승인과 주문 저장은 ACID만으로 모두 해결되지 않는다. DB 안의 주문/재고 변경은 transaction으로 묶을 수 있지만, 외부 PG 승인 HTTP 호출은 같은 DB transaction에 포함되지 않는다. 이 경우 idempotency key, outbox, 보상 처리 같은 설계가 필요하다.

재고 차감은 consistency와 isolation이 모두 중요하다. `stock >= 0` check만 있어도 동시에 두 주문이 같은 재고를 읽고 차감하면 lost update가 날 수 있다. UPDATE 조건, row lock, optimistic lock을 함께 검토한다.

감사 로그나 정산 데이터는 durability 요구가 높다. "로그는 나중에 유실되어도 됨"과 "결제 원장은 commit 후 반드시 보존"은 다른 요구사항이다.

## 예시

```sql
BEGIN;

INSERT INTO orders(order_id, user_id, status)
VALUES (1001, 10, 'CREATED');

INSERT INTO order_lines(order_id, line_no, product_id, quantity)
VALUES (1001, 1, 5, 2);

UPDATE products
SET stock = stock - 2
WHERE product_id = 5
  AND stock >= 2;

COMMIT;
```

이 흐름에서 주문 생성, 주문 라인 생성, 재고 차감은 하나의 논리 작업이다. 중간에 하나라도 실패하면 rollback해야 원자성이 유지된다.

## 흔한 실수

- ACID가 외부 API 호출까지 자동으로 묶는다고 생각한다.
  ```java
  @Transactional
  void pay() {
      orderRepository.save(order);
      pgClient.approve(payment); // DB 트랜잭션 밖의 외부 세계
  }
  ```
- Consistency를 DB constraint 없이 애플리케이션 if문에만 맡긴다.
  ```sql
  email VARCHAR(255) NOT NULL -- UNIQUE 없음
  ```
- Durability 요구가 다른 데이터를 같은 방식으로 저장한다.
  ```text
  debug log와 payment ledger를 같은 보존 정책으로 취급
  ```

## 체크 질문

1. Atomicity와 Durability는 각각 어떤 실패 상황을 다루는가?
2. Consistency에서 DB constraint와 애플리케이션 도메인 규칙은 어떻게 나뉘는가?
3. Isolation level을 낮추면 어떤 성능/정합성 trade-off가 생기는가?
4. 외부 결제 승인과 DB 주문 저장을 하나의 ACID transaction으로 묶기 어려운 이유는 무엇인가?

## 요약

ACID는 트랜잭션의 원자성, 일관성, 격리성, 지속성을 뜻한다. 백엔드에서는 이 네 성질을 주문/결제/재고/포인트 같은 use case 요구사항으로 분해해야 한다. DB transaction은 강력하지만 외부 API, 메시지 발행, 분산 저장소까지 자동으로 원자화하지는 않는다.

## 참고 출처

- [PostgreSQL Documentation - Transactions](https://www.postgresql.org/docs/current/tutorial-transactions.html): transaction이 여러 SQL 작업을 commit/rollback 단위로 묶는다는 설명을 반영했다.
- [MySQL 8.4 Reference Manual - InnoDB and ACID Model](https://dev.mysql.com/doc/refman/8.4/en/mysql-acid.html): InnoDB의 ACID 성질과 durability/consistency 관점을 반영했다.
- [PostgreSQL Documentation - Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html): isolation level과 동시성 현상의 관계를 반영했다.

## 자체 검수

이 유닛은 Atomicity, Consistency, Isolation, Durability, transaction boundary, WAL, MVCC처럼 ACID 전용 개념을 중심으로 작성했다. 예시도 주문/주문라인/재고 차감을 하나의 원자 작업으로 묶는 흐름이라 다른 트랜잭션 세부 유닛에 그대로 붙이면 초점이 넓어진다.
