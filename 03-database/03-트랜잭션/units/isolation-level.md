# 격리 수준

## 학습 목표

- READ UNCOMMITTED, READ COMMITTED, REPEATABLE READ, SERIALIZABLE의 차이를 설명할 수 있다.
- Dirty read, non-repeatable read, phantom read, serialization failure가 격리 수준과 어떻게 연결되는지 이해한다.
- 백엔드에서 기본 isolation level을 맹신하지 않고 use case별 정합성 요구를 판단할 수 있다.

## 핵심 개념

격리 수준은 동시에 실행되는 트랜잭션들이 서로의 변경을 얼마나 강하게 격리할지 정하는 설정이다. 격리가 강할수록 동시성 이상 현상은 줄어들지만 lock, retry, serialization failure, 처리량 비용이 늘 수 있다.

SQL 표준은 READ UNCOMMITTED, READ COMMITTED, REPEATABLE READ, SERIALIZABLE을 정의한다. READ UNCOMMITTED는 commit되지 않은 변경을 읽을 수 있는 수준이고, READ COMMITTED는 commit된 데이터만 읽는다. REPEATABLE READ는 같은 트랜잭션 안에서 같은 row를 다시 읽을 때 값이 바뀌지 않도록 보장하는 수준이고, SERIALIZABLE은 트랜잭션들이 직렬로 실행된 것과 같은 결과를 목표로 한다.

DB마다 구현과 현상 허용 범위가 다르다. PostgreSQL은 READ UNCOMMITTED를 READ COMMITTED처럼 처리하고, REPEATABLE READ에서 phantom read를 허용하지 않는다고 문서화한다. MySQL InnoDB의 REPEATABLE READ는 MVCC와 next-key lock 등 구현 특성이 있다. 따라서 isolation level 이름만 보고 모든 DB가 동일하게 동작한다고 가정하면 안 된다.

## 동작 원리

READ COMMITTED에서는 statement마다 새 snapshot을 볼 수 있다. 같은 트랜잭션 안에서 첫 SELECT와 두 번째 SELECT 사이에 다른 트랜잭션이 commit하면 두 번째 SELECT는 새 값을 볼 수 있다. 이것이 non-repeatable read 가능성이다.

REPEATABLE READ에서는 트랜잭션이 시작된 시점 또는 첫 읽기 시점의 snapshot을 유지하는 방식으로 같은 row의 반복 읽기를 안정화한다. 하지만 DB 구현에 따라 range 조건에 새로 들어온 row, 즉 phantom을 어떻게 처리하는지가 다르다.

SERIALIZABLE은 가장 강한 격리지만, 동시성 충돌이 있으면 한 트랜잭션을 실패시킬 수 있다. 애플리케이션은 serialization failure를 재시도할 준비가 필요하다.

## 백엔드 실무 연결

일반 조회 API는 READ COMMITTED로 충분한 경우가 많다. 하지만 재고 차감, 쿠폰 발급, 포인트 사용처럼 경쟁이 있는 업데이트는 단순 isolation 설정보다 UPDATE 조건, row lock, optimistic lock, unique constraint가 더 직접적일 수 있다.

정산 배치처럼 한 시점의 일관된 snapshot이 필요하면 REPEATABLE READ 또는 DB의 snapshot isolation 기능을 검토한다. 배치 중간에 새 주문이 들어와도 이번 배치 기준에는 포함하지 않는 식이다.

SERIALIZABLE을 사용하면 정합성은 강해질 수 있지만, 고트래픽 API에서 serialization failure 재시도가 늘어날 수 있다. 재시도 정책, idempotency, 사용자 응답 시간에 대한 설계가 필요하다.

## 예시

```sql
BEGIN;
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

SELECT balance FROM accounts WHERE account_id = 1;
-- 다른 트랜잭션이 같은 계좌 balance를 변경하고 COMMIT
SELECT balance FROM accounts WHERE account_id = 1;

COMMIT;
```

REPEATABLE READ에서는 같은 트랜잭션 안의 반복 조회가 같은 snapshot을 보도록 기대한다. 단, 실제 보장 범위와 phantom 처리 방식은 DB별 문서를 확인해야 한다.

## 흔한 실수

- isolation level 이름이 모든 DB에서 같은 현상을 보장한다고 믿는다.
  ```sql
  SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
  ```
- SERIALIZABLE이면 재시도 로직이 필요 없다고 생각한다.
  ```java
  // serialization failure 발생 시 retry 정책 필요
  ```
- READ COMMITTED에서 같은 트랜잭션의 반복 SELECT가 항상 같은 결과라고 가정한다.
  ```sql
  SELECT stock FROM products WHERE product_id = 1;
  SELECT stock FROM products WHERE product_id = 1;
  ```

## 체크 질문

1. READ COMMITTED에서 statement마다 다른 snapshot을 볼 수 있다는 말은 무엇인가?
2. REPEATABLE READ와 SERIALIZABLE은 어떤 정합성/성능 trade-off를 만드는가?
3. PostgreSQL과 MySQL의 isolation 구현 차이를 확인해야 하는 이유는 무엇인가?
4. SERIALIZABLE에서 serialization failure가 발생하면 애플리케이션은 무엇을 해야 하는가?

## 요약

격리 수준은 동시 트랜잭션 간 관찰 가능성을 조절한다. READ COMMITTED, REPEATABLE READ, SERIALIZABLE은 이름은 같아도 DB 구현에 따라 세부 보장이 다르다. 백엔드에서는 use case의 정합성 요구에 맞춰 isolation, lock, constraint, retry를 함께 설계해야 한다.

## 참고 출처

- [PostgreSQL Documentation - Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html): PostgreSQL isolation level과 dirty/nonrepeatable/phantom read 허용 표를 반영했다.
- [MySQL 8.4 Reference Manual - InnoDB Transaction Isolation Levels](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html): InnoDB isolation level과 locking read/MVCC 특성을 반영했다.
- [PostgreSQL Documentation - SET TRANSACTION](https://www.postgresql.org/docs/current/sql-set-transaction.html): transaction isolation 설정 방법을 예시에 반영했다.

## 자체 검수

이 유닛은 READ COMMITTED, REPEATABLE READ, SERIALIZABLE, snapshot, isolation level, serialization failure처럼 격리 수준 전용 개념으로 구성했다. 예시도 반복 조회 snapshot 차이를 다루므로 dirty read나 lost update 개별 현상 유닛과 구분된다.
