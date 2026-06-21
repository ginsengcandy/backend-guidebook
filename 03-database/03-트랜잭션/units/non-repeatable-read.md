# Non-repeatable Read

## 학습 목표

- Non-repeatable read가 같은 트랜잭션 안에서 같은 row를 다시 읽었을 때 값이 바뀌는 현상임을 설명할 수 있다.
- READ COMMITTED와 REPEATABLE READ의 반복 조회 차이를 이해한다.
- 백엔드에서 검증 후 처리 사이에 값이 바뀌는 문제를 예방할 수 있다.

## 핵심 개념

Non-repeatable read는 한 트랜잭션 안에서 같은 row를 두 번 읽었는데, 중간에 다른 트랜잭션이 commit한 변경 때문에 값이 달라지는 현상이다. 첫 번째 읽기와 두 번째 읽기가 반복 가능하지 않다는 뜻이다.

예를 들어 트랜잭션 A가 주문 상태를 `CREATED`로 읽고 취소 가능하다고 판단했다. 그 사이 트랜잭션 B가 같은 주문을 `SHIPPED`로 바꾸고 commit했다. A가 다시 읽으면 상태가 `SHIPPED`로 바뀌어 있다. A가 첫 번째 읽기만 믿고 취소를 진행하면 배송된 주문을 취소할 수 있다.

READ COMMITTED에서는 statement마다 최신 committed 값을 볼 수 있으므로 non-repeatable read가 가능하다. REPEATABLE READ에서는 같은 트랜잭션 안의 반복 조회가 같은 snapshot을 보도록 보장하는 것이 핵심이다.

## 동작 원리

READ COMMITTED에서 SELECT는 실행 시점에 commit된 데이터를 읽는다. 같은 트랜잭션이어도 두 SELECT 사이에 다른 트랜잭션이 commit하면 두 번째 SELECT는 새 값을 볼 수 있다.

REPEATABLE READ는 트랜잭션 snapshot을 유지해 같은 row의 값이 바뀌어 보이지 않게 한다. 하지만 "보이지 않는다"와 "업데이트 충돌이 안전하게 해결된다"는 다른 문제다. 실제 update에는 lock, write conflict, retry 정책이 필요할 수 있다.

Non-repeatable read는 특히 check-then-act 패턴에서 위험하다. 먼저 조회해서 가능 여부를 판단하고, 나중에 update하는 사이 값이 바뀔 수 있기 때문이다.

## 백엔드 실무 연결

주문 취소 API는 `SELECT status` 후 애플리케이션에서 검사하고 다시 `UPDATE status`를 하는 패턴보다, 조건부 UPDATE를 사용하는 것이 안전하다. `WHERE order_id = ? AND status = 'CREATED'`로 update하고 row count를 확인하면 상태가 바뀐 경우 실패로 처리할 수 있다.

포인트 사용도 비슷하다. 잔액을 읽고 충분하다고 판단한 뒤 차감하기 전에 다른 요청이 차감할 수 있다. `UPDATE points SET balance = balance - ? WHERE user_id = ? AND balance >= ?`처럼 조건을 update에 포함한다.

조회용 report에서는 non-repeatable read가 문제 아닐 수 있지만, 같은 트랜잭션 안에서 검증과 변경을 묶는 use case에서는 치명적일 수 있다.

## 예시

```sql
-- 안전한 조건부 업데이트
UPDATE orders
SET status = 'CANCELED', canceled_at = now()
WHERE order_id = 1001
  AND status = 'CREATED';
```

애플리케이션은 affected row count가 1이면 취소 성공, 0이면 이미 상태가 바뀐 것으로 처리한다. 반복 SELECT에 의존하지 않는다.

## 흔한 실수

- 읽은 값을 오래 믿고 나중에 update한다.
  ```java
  Order order = repository.findById(id);
  if (order.status() == CREATED) repository.cancel(id);
  ```
- REPEATABLE READ snapshot이 외부 세계까지 고정한다고 생각한다.
  ```text
  같은 트랜잭션에서 안 보일 뿐, 다른 트랜잭션의 commit은 실제로 존재한다.
  ```
- 조건부 UPDATE row count를 확인하지 않는다.
  ```java
  jdbc.update(cancelSql, orderId);
  return "canceled";
  ```

## 체크 질문

1. Non-repeatable read는 같은 row를 두 번 읽을 때 어떤 차이가 생기는 현상인가?
2. READ COMMITTED에서 non-repeatable read가 가능한 이유는 무엇인가?
3. Check-then-act 패턴이 왜 위험한가?
4. 조건부 UPDATE와 affected row count 확인은 non-repeatable read 위험을 어떻게 줄이는가?

## 요약

Non-repeatable read는 같은 트랜잭션 안에서 같은 row를 반복 조회했을 때 값이 바뀌어 보이는 현상이다. 백엔드에서는 조회 후 검증하고 나중에 수정하는 check-then-act 패턴에서 자주 위험해진다. 조건부 UPDATE, row count 확인, 적절한 isolation/lock으로 방어한다.

## 참고 출처

- [PostgreSQL Documentation - Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html): nonrepeatable read 정의와 isolation level별 허용 여부를 반영했다.
- [MySQL 8.4 Reference Manual - InnoDB Transaction Isolation Levels](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html): READ COMMITTED/REPEATABLE READ에서 consistent read 차이를 반영했다.
- [Isolation (database systems) - Wikipedia](https://en.wikipedia.org/wiki/Isolation_%28database_systems%29): non-repeatable read를 반복 조회 값 변경 현상으로 설명하는 배경을 반영했다.

## 자체 검수

이 유닛은 non-repeatable read, repeated SELECT, check-then-act, conditional UPDATE, affected row count처럼 반복 읽기 전용 문제로 구성했다. 예시도 주문 취소 상태 변경 경쟁을 다루므로 dirty read나 phantom read와 명확히 다르다.
