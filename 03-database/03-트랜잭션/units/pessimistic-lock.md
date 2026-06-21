# 비관적 락

## 학습 목표

- 비관적 락이 충돌이 발생한다고 가정하고 먼저 lock을 획득해 다른 트랜잭션을 기다리게 하는 방식임을 설명할 수 있다.
- `SELECT FOR UPDATE`, lock wait, timeout, deadlock, pessimistic write/read를 이해한다.
- 백엔드에서 재고, 계좌, 선착순 처리에 비관적 락을 적용할 때의 장단점을 판단할 수 있다.

## 핵심 개념

비관적 락은 동시 충돌이 일어날 가능성이 높다고 보고, 데이터를 읽는 시점부터 lock을 잡아 다른 트랜잭션의 변경을 막는 방식이다. "나중에 충돌을 감지"하는 낙관적 락과 달리, 먼저 잠가서 충돌을 대기 상태로 만든다.

SQL에서는 `SELECT ... FOR UPDATE`가 대표적이다. 조회한 row에 update lock을 걸어 다른 트랜잭션이 같은 row를 수정하려면 기다리게 한다. JPA에서는 `PESSIMISTIC_WRITE`, `PESSIMISTIC_READ` lock mode를 사용할 수 있다.

비관적 락은 정합성에는 직관적이지만 비용이 있다. Lock을 기다리는 요청의 latency가 늘고, transaction이 길면 throughput이 떨어지며, 여러 row를 잠그면 deadlock 위험도 커진다.

## 동작 원리

트랜잭션 A가 `SELECT ... FOR UPDATE`로 상품 row를 읽으면 A가 commit/rollback할 때까지 해당 row의 변경 lock이 유지된다. 트랜잭션 B가 같은 row를 update하려 하면 대기한다. A가 끝나면 B가 lock을 얻고 진행한다.

Lock timeout을 설정하면 너무 오래 기다리는 요청을 실패시킬 수 있다. 실패한 요청은 사용자에게 재시도 안내를 하거나, 짧은 backoff 후 재시도할 수 있다. 무한 대기는 thread/connection pool 고갈로 이어질 수 있다.

비관적 락은 반드시 transaction 안에서 의미가 있다. Transaction 없이 `SELECT FOR UPDATE`를 실행하면 statement가 끝나며 lock이 바로 풀릴 수 있어 보호하려던 후속 update를 보호하지 못한다.

## 백엔드 실무 연결

계좌 잔액 이체처럼 충돌 시 재시도보다 대기가 더 자연스러운 작업에는 비관적 락이 적합할 수 있다. 다만 여러 계좌를 잠글 때는 항상 같은 순서로 잠가 deadlock을 줄인다.

선착순 쿠폰이나 재고 차감은 비관적 락을 쓸 수 있지만, hot row 하나에 모든 요청이 몰리면 병목이 된다. 조건부 UPDATE, Redis atomic counter, queue, 재고 분할 같은 대안과 비교한다.

비관적 락을 잡은 transaction 안에서는 외부 API 호출, 긴 계산, 사용자 입력 대기를 넣지 않는다. Lock을 잡은 구간은 가능한 짧아야 한다.

## 예시

```sql
BEGIN;

SELECT stock
FROM products
WHERE product_id = 5
FOR UPDATE;

UPDATE products
SET stock = stock - 1
WHERE product_id = 5
  AND stock >= 1;

COMMIT;
```

상품 row를 먼저 잠근 뒤 재고를 차감한다. 이 transaction 안에 결제 HTTP 호출을 넣으면 다른 주문 요청이 오래 기다릴 수 있다.

## 흔한 실수

- Transaction 없이 `FOR UPDATE`를 사용한다.
  ```sql
  SELECT * FROM products WHERE product_id = 5 FOR UPDATE;
  -- 바로 statement 종료 후 lock 해제 가능
  ```
- 비관적 락 안에서 외부 API를 호출한다.
  ```java
  findProductForUpdate(id);
  paymentClient.approve(); // lock 보유 시간 증가
  ```
- Hot row 병목을 무시한다.
  ```text
  coupon.remaining_count row 하나에 모든 발급 요청 집중
  ```

## 체크 질문

1. 비관적 락과 낙관적 락은 충돌을 다루는 시점이 어떻게 다른가?
2. `SELECT FOR UPDATE`는 왜 transaction 안에서 사용해야 하는가?
3. Lock timeout이 없으면 서버 자원에 어떤 문제가 생길 수 있는가?
4. Hot row에 비관적 락을 적용할 때 어떤 대안을 함께 검토해야 하는가?

## 요약

비관적 락은 충돌 가능성을 전제로 먼저 lock을 잡아 다른 트랜잭션을 기다리게 하는 방식이다. `SELECT FOR UPDATE`와 JPA `PESSIMISTIC_WRITE`가 대표적이다. 백엔드에서는 정합성이 중요한 hot path에 사용할 수 있지만, lock wait, timeout, deadlock, hot row 병목을 반드시 설계해야 한다.

## 참고 출처

- [PostgreSQL Documentation - SELECT Locking Clause](https://www.postgresql.org/docs/current/sql-select.html): `FOR UPDATE`, `NOWAIT`, `SKIP LOCKED` 등 locking clause를 반영했다.
- [MySQL 8.4 Reference Manual - InnoDB Locking Reads](https://dev.mysql.com/doc/refman/8.4/en/innodb-locking-reads.html): `SELECT ... FOR UPDATE`와 locking read 동작을 반영했다.
- [Spring Data JPA Reference - Locking](https://docs.spring.io/spring-data/jpa/reference/jpa/locking.html): JPA lock mode를 repository query에 적용하는 방식을 반영했다.

## 자체 검수

이 유닛은 pessimistic lock, SELECT FOR UPDATE, PESSIMISTIC_WRITE, lock wait, timeout, hot row, deadlock처럼 비관적 락 전용 개념으로 구성했다. 예시도 상품 row를 먼저 잠그고 재고를 차감하는 방식이라 version 비교 중심의 낙관적 락 유닛과 구별된다.
