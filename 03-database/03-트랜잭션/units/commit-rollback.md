# 커밋과 롤백

## 학습 목표

- COMMIT과 ROLLBACK이 트랜잭션 변경을 확정하거나 취소하는 명령임을 설명할 수 있다.
- auto-commit, savepoint, transaction status, exception handling을 이해한다.
- 백엔드에서 예외 발생 시 rollback 정책과 외부 side effect 순서를 안전하게 설계할 수 있다.

## 핵심 개념

COMMIT은 트랜잭션 안에서 수행한 변경을 확정한다. COMMIT 이후 다른 트랜잭션이 그 결과를 볼 수 있고, DB는 durability 정책에 따라 장애 이후에도 결과를 보존하려고 한다.

ROLLBACK은 트랜잭션 안에서 수행한 변경을 취소한다. 주문 insert 후 재고 차감이 실패하면 rollback으로 주문 insert까지 되돌릴 수 있다. rollback은 DB 내부 변경에 대한 것이며, 이미 호출된 외부 API나 이미 발송된 이메일을 자동으로 취소하지 않는다.

Auto-commit은 각 SQL statement를 자동으로 하나의 트랜잭션으로 실행하는 모드다. JDBC connection은 기본적으로 auto-commit이 켜져 있는 경우가 많다. 여러 statement를 하나로 묶으려면 auto-commit을 끄거나 프레임워크 transaction을 사용한다.

Savepoint는 긴 트랜잭션 안에서 일부 지점으로만 rollback할 수 있게 한다. 전체 작업은 유지하면서 특정 하위 작업만 취소해야 하는 경우에 쓸 수 있지만, 애플리케이션 로직을 복잡하게 만들 수 있다.

## 동작 원리

트랜잭션은 BEGIN으로 시작해 COMMIT 또는 ROLLBACK으로 끝난다. 오류가 발생하면 DB와 드라이버는 transaction을 실패 상태로 둘 수 있다. 이 상태에서 계속 SQL을 실행하려 하면 "current transaction is aborted" 같은 오류가 이어질 수 있으므로 rollback 후 새 transaction을 시작해야 한다.

Spring `@Transactional`에서는 메서드가 정상 종료되면 commit하고, 기본적으로 unchecked exception이 던져지면 rollback한다. checked exception은 기본 rollback 대상이 아닐 수 있어 `rollbackFor` 설정이 필요할 수 있다.

Commit 시점은 이벤트 발행과 중요하게 연결된다. transaction 안에서 Kafka 메시지를 먼저 발행하고 이후 DB commit이 실패하면 메시지는 나갔는데 데이터는 없는 상태가 된다. 반대로 DB commit 후 메시지 발행이 실패하면 데이터는 있는데 이벤트가 없다. outbox pattern은 이 간극을 줄이는 대표 방법이다.

## 백엔드 실무 연결

회원 가입 중 사용자 insert와 권한 insert는 같은 transaction으로 묶는 것이 자연스럽다. 하지만 가입 축하 이메일은 rollback 대상이 아니다. DB commit 이후 발송하거나 outbox에 기록한 뒤 별도 worker가 발송하는 편이 안전하다.

예외를 catch하고 삼키면 transaction manager가 실패를 모를 수 있다. 비즈니스 실패를 정상 return으로 바꿀지, 예외로 던져 rollback할지 정책을 명확히 해야 한다.

Batch 작업에서 일부 row 실패만 건너뛰고 나머지를 commit해야 한다면 savepoint나 chunk transaction을 검토한다. 한 transaction에 너무 많은 row를 넣으면 lock 보유 시간과 rollback 비용이 커진다.

## 예시

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 10000
WHERE account_id = 1;

UPDATE accounts
SET balance = balance + 10000
WHERE account_id = 2;

COMMIT;
```

계좌 이체에서는 출금과 입금이 함께 commit되어야 한다. 입금 update가 실패하면 출금 update도 rollback해야 한다.

## 흔한 실수

- 예외를 catch한 뒤 rollback 신호 없이 정상 종료한다.
  ```java
  @Transactional
  void register() {
      try { saveUser(); }
      catch (Exception e) { log.warn("ignored", e); }
  }
  ```
- DB rollback이 외부 side effect도 되돌린다고 생각한다.
  ```java
  emailClient.sendWelcomeEmail(user.email());
  throw new RuntimeException(); // 이메일은 이미 발송됨
  ```
- 긴 batch를 하나의 transaction으로 묶는다.
  ```java
  @Transactional
  void importAll(List<Row> rows) { rows.forEach(this::insert); }
  ```

## 체크 질문

1. COMMIT과 ROLLBACK은 각각 트랜잭션 변경을 어떻게 처리하는가?
2. Auto-commit이 켜져 있으면 여러 SQL statement의 원자성은 어떻게 되는가?
3. Spring에서 checked exception이 rollback되지 않을 수 있다는 점은 어떤 버그를 만들 수 있는가?
4. 이메일 발송이나 Kafka publish를 DB transaction과 함께 다룰 때 어떤 순서 문제가 생기는가?

## 요약

COMMIT은 트랜잭션 변경을 확정하고 ROLLBACK은 취소한다. Auto-commit, savepoint, exception propagation, rollback policy가 실제 동작을 좌우한다. 백엔드에서는 DB 변경과 외부 side effect를 같은 rollback 대상으로 착각하지 말고, commit 이후 처리나 outbox 같은 설계를 고려해야 한다.

## 참고 출처

- [PostgreSQL Documentation - Transactions](https://www.postgresql.org/docs/current/tutorial-transactions.html): BEGIN, COMMIT, ROLLBACK과 savepoint 개념을 반영했다.
- [PostgreSQL Documentation - ROLLBACK](https://www.postgresql.org/docs/current/sql-rollback.html): ROLLBACK이 현재 transaction 변경을 취소한다는 설명을 반영했다.
- [Spring Framework Reference - Declarative Transaction Management](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative.html): `@Transactional`과 rollback policy 관점을 반영했다.

## 자체 검수

이 유닛은 COMMIT, ROLLBACK, auto-commit, savepoint, rollbackFor, side effect, outbox처럼 커밋/롤백 경계 전용 개념으로 구성했다. 예시도 계좌 이체와 외부 이메일 발송 순서 문제라 ACID 개념 설명과 구별된다.
