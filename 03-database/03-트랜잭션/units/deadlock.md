# 데드락

## 학습 목표

- 데드락이 두 개 이상의 트랜잭션이 서로 가진 락을 기다리며 진행하지 못하는 상태임을 설명할 수 있다.
- lock order, deadlock detection, victim transaction, retry를 이해한다.
- 백엔드에서 데드락을 줄이는 쿼리 순서와 재시도 정책을 설계할 수 있다.

## 핵심 개념

데드락은 트랜잭션들이 서로가 가진 lock을 기다리면서 아무도 진행하지 못하는 상태다. 트랜잭션 A가 row 1을 잠그고 row 2를 기다리고, 트랜잭션 B가 row 2를 잠그고 row 1을 기다리면 순환 대기가 생긴다.

DB는 보통 deadlock을 감지하고, 한 트랜잭션을 victim으로 선택해 abort/rollback한다. 그러면 다른 트랜잭션은 진행할 수 있다. 애플리케이션 입장에서는 deadlock 오류가 발생한 트랜잭션을 재시도할지 결정해야 한다.

데드락은 버그가 아니라 동시성 시스템에서 발생 가능한 현상이다. 중요한 것은 발생 빈도를 낮추고, 발생 시 안전하게 재시도하는 것이다.

## 동작 원리

데드락은 lock 획득 순서가 일관되지 않을 때 자주 발생한다. A 요청은 계좌 1 후 계좌 2를 잠그고, B 요청은 계좌 2 후 계좌 1을 잠그면 이체 작업에서 데드락이 난다.

DB의 deadlock detector는 wait-for graph를 분석해 순환을 찾는다. 순환이 발견되면 비용이 낮거나 rollback하기 쉬운 트랜잭션 하나를 실패시킨다. 실패한 트랜잭션의 변경은 rollback되고 lock이 해제된다.

Deadlock timeout과 lock wait timeout은 다르다. Deadlock은 순환 대기를 감지한 것이고, lock wait timeout은 오래 기다렸지만 반드시 순환이라고 단정하지는 않는다.

## 백엔드 실무 연결

계좌 이체, 재고 이동, 쿠폰 묶음 발급처럼 여러 row를 한 transaction에서 수정하는 use case는 lock 순서를 통일해야 한다. 항상 작은 ID부터 잠그는 식으로 순서를 정하면 데드락 가능성이 줄어든다.

Batch update와 실시간 API가 같은 테이블을 다른 순서로 update하면 데드락이 생길 수 있다. 배치도 운영 트래픽과 같은 lock order를 사용하거나, chunk 크기를 줄이고 retry를 둔다.

Deadlock 오류는 사용자에게 무조건 500으로 끝내기보다 재시도 가능한 일시 오류로 볼 수 있다. 다만 결제 같은 외부 side effect가 섞인 transaction은 재시도 idempotency가 먼저 필요하다.

## 예시

```sql
-- Transaction A
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE account_id = 1;
UPDATE accounts SET balance = balance + 100 WHERE account_id = 2;

-- Transaction B
BEGIN;
UPDATE accounts SET balance = balance - 50 WHERE account_id = 2;
UPDATE accounts SET balance = balance + 50 WHERE account_id = 1;
```

A와 B가 서로 반대 순서로 row를 잠그면 데드락이 발생할 수 있다. 항상 작은 account_id부터 잠그면 위험을 줄일 수 있다.

## 흔한 실수

- 여러 row를 정렬 없이 입력 순서대로 잠근다.
  ```java
  for (Long id : request.accountIds()) lockAccount(id);
  ```
- 데드락 오류를 재시도하지 않는다.
  ```java
  catch (DeadlockException e) { throw e; }
  ```
- 재시도는 넣었지만 idempotency를 고려하지 않는다.
  ```java
  retry(() -> approvePaymentAndUpdateDb());
  ```

## 체크 질문

1. 데드락에서 순환 대기는 어떤 형태로 만들어지는가?
2. Lock 획득 순서를 통일하면 데드락 가능성이 줄어드는 이유는 무엇인가?
3. Deadlock detection 후 DB는 보통 어떤 트랜잭션을 어떻게 처리하는가?
4. Deadlock retry 전에 idempotency를 확인해야 하는 이유는 무엇인가?

## 요약

데드락은 여러 트랜잭션이 서로의 lock을 기다리며 진행하지 못하는 상태다. DB는 데드락을 감지해 한 트랜잭션을 실패시키고, 애플리케이션은 재시도 정책을 가져야 한다. 백엔드에서는 lock order 통일, 짧은 transaction, chunk batch, idempotent retry로 위험을 줄인다.

## 참고 출처

- [PostgreSQL Documentation - Deadlocks](https://www.postgresql.org/docs/current/explicit-locking.html#LOCKING-DEADLOCKS): 데드락 예시와 lock 순서 통일 권고를 반영했다.
- [MySQL 8.4 Reference Manual - InnoDB Deadlocks](https://dev.mysql.com/doc/refman/8.4/en/innodb-deadlocks.html): InnoDB deadlock detection과 retry 필요성을 반영했다.
- [PostgreSQL Documentation - Error Codes](https://www.postgresql.org/docs/current/errcodes-appendix.html): deadlock detected 오류를 애플리케이션에서 식별하는 관점을 반영했다.

## 자체 검수

이 유닛은 deadlock, wait-for graph, victim transaction, lock order, deadlock retry, lock wait timeout처럼 데드락 전용 개념으로 구성했다. 예시도 계좌 두 개를 반대 순서로 잠그는 시나리오라 일반 락 유닛과 구별된다.
