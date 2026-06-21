# 트랜잭션

## 학습 목표

- 트랜잭션이 여러 SQL 작업을 하나의 논리적 작업 단위로 묶는다는 점을 설명할 수 있다.
- ACID, commit, rollback, isolation, lock, deadlock의 기본 의미를 이해한다.
- 백엔드에서 주문 생성, 결제 반영, 재고 차감, 포인트 적립을 transaction boundary로 설계할 수 있다.

## 핵심 개념

트랜잭션은 데이터베이스에서 여러 작업을 하나의 논리적 단위로 묶는 메커니즘이다. 주문 생성에서 주문 행 insert, 주문 라인 insert, 재고 차감, 결제 상태 기록이 일부만 성공하면 데이터가 깨진다. 트랜잭션은 모두 성공하거나 모두 취소되도록 돕는다.

ACID는 트랜잭션의 네 성질이다. Atomicity는 전부 성공하거나 전부 실패하는 성질, Consistency는 제약조건과 규칙을 만족하는 상태로 이동하는 성질, Isolation은 동시에 실행되는 트랜잭션이 서로 간섭하지 않도록 하는 성질, Durability는 commit된 결과가 장애 후에도 보존되는 성질이다.

Commit은 트랜잭션의 변경을 확정한다. Rollback은 트랜잭션 안의 변경을 취소한다. DB는 로그와 잠금, MVCC 같은 기법으로 트랜잭션을 구현한다.

Isolation level은 동시 트랜잭션 사이에서 어떤 현상을 허용할지 정한다. READ COMMITTED, REPEATABLE READ, SERIALIZABLE 같은 수준이 있고, dirty read, non-repeatable read, phantom read, lost update와 연결된다.

## 동작 원리

트랜잭션은 `BEGIN`으로 시작하고 SQL 작업을 수행한 뒤 `COMMIT` 또는 `ROLLBACK`으로 끝난다. Auto-commit이 켜져 있으면 각 statement가 자동으로 하나의 트랜잭션이 된다.

동시성 제어는 DB마다 구현이 다르다. PostgreSQL은 MVCC를 사용해 reader와 writer 간 blocking을 줄인다. MySQL InnoDB도 transaction과 row-level locking, MVCC를 제공한다. 하지만 "읽기는 항상 막히지 않는다"나 "쓰기 충돌은 자동 해결된다"처럼 단순화하면 안 된다.

Lock은 같은 row나 index range를 동시에 변경하지 못하게 막는다. 두 트랜잭션이 서로의 lock을 기다리면 deadlock이 발생할 수 있다. DB는 deadlock을 감지하고 하나의 트랜잭션을 실패시킨다. 애플리케이션은 deadlock/serialization failure를 재시도할 수 있어야 한다.

## 백엔드 실무 연결

Spring의 `@Transactional`은 service method를 transaction boundary로 만들 때 자주 쓴다. 하지만 같은 class 내부 method 호출에는 proxy가 적용되지 않을 수 있고, checked exception rollback 정책도 확인해야 한다.

외부 API 호출을 DB transaction 안에 오래 넣으면 lock 보유 시간이 길어진다. 결제 승인 HTTP 호출이 3초 걸리는 동안 재고 row lock을 잡고 있으면 다른 주문이 대기한다. outbox pattern이나 상태 분리로 transaction을 짧게 유지하는 설계를 고려한다.

트랜잭션은 단일 DB 안의 원자성을 제공한다. DB update와 Kafka publish, 외부 결제 승인까지 모두 하나의 ACID transaction으로 묶기는 어렵다. 이런 경우 idempotency, outbox, saga, 보상 트랜잭션 같은 패턴이 필요할 수 있다.

## 예시

```sql
BEGIN;

INSERT INTO orders(order_id, user_id, status)
VALUES (100, 10, 'CREATED');

UPDATE products
SET stock = stock - 1
WHERE product_id = 5
  AND stock > 0;

COMMIT;
```

재고 차감이 실제로 1행을 갱신했는지 확인하지 않으면 재고 부족인데도 주문이 생성될 수 있다. 애플리케이션은 update row count를 확인하고 부족하면 rollback해야 한다.

## 흔한 실수

- 트랜잭션 안에서 느린 외부 API를 호출한다.
  ```java
  @Transactional
  void order() {
      stock.decrease();
      paymentClient.approve(); // lock 보유 시간 증가
  }
  ```
- update row count를 확인하지 않는다.
  ```sql
  UPDATE products SET stock = stock - 1 WHERE product_id = ? AND stock > 0;
  ```
- `@Transactional`이 내부 호출에도 항상 적용된다고 생각한다.
  ```java
  public void outer() { inner(); }
  @Transactional public void inner() { }
  ```

## 체크 질문

1. Atomicity와 Durability는 각각 어떤 실패 상황을 다루는가?
2. Auto-commit이 켜져 있으면 SQL statement는 어떤 transaction boundary를 가지는가?
3. 외부 API 호출을 DB transaction 안에 넣으면 어떤 lock 문제가 생길 수 있는가?
4. 단일 DB transaction으로 메시지 발행까지 원자적으로 묶기 어려운 이유는 무엇인가?

## 요약

트랜잭션은 여러 DB 작업을 하나의 논리적 단위로 묶어 ACID 성질을 제공한다. Commit과 rollback, isolation level, lock, deadlock은 백엔드 데이터 정합성의 핵심이다. 주문, 결제, 재고 같은 use case에서는 transaction boundary를 짧고 명확하게 잡고, 외부 시스템과의 원자성은 별도 패턴으로 설계해야 한다.

## 참고 출처

- [PostgreSQL Documentation - Transactions](https://www.postgresql.org/docs/current/tutorial-transactions.html): BEGIN/COMMIT/ROLLBACK과 transaction 기본 동작을 반영했다.
- [PostgreSQL Documentation - Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html): isolation level과 동시성 현상 설명을 반영했다.
- [MySQL 8.4 Reference Manual - InnoDB and Transactions](https://dev.mysql.com/doc/refman/8.4/en/mysql-acid.html): InnoDB ACID와 transaction durability/consistency 관점을 반영했다.

## 자체 검수

이 유닛은 transaction, ACID, commit, rollback, isolation level, lock, deadlock, auto-commit, row count처럼 트랜잭션 전용 용어로 구성했다. 예시도 주문 생성과 재고 차감의 원자성 문제를 다루므로 RDB 기본의 다른 조회 중심 유닛과 구별된다.
