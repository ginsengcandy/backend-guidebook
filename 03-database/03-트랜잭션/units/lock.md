# 락

## 학습 목표

- DB 락이 동시 트랜잭션의 읽기/쓰기 충돌을 제어하는 장치임을 설명할 수 있다.
- row lock, table lock, shared lock, exclusive lock, lock wait를 구분할 수 있다.
- 백엔드에서 `SELECT FOR UPDATE`, UPDATE 조건, lock timeout을 안전하게 사용할 수 있다.

## 핵심 개념

락은 여러 트랜잭션이 같은 데이터에 동시에 접근할 때 정합성을 지키기 위한 동시성 제어 장치다. 한 트랜잭션이 row를 수정하는 동안 다른 트랜잭션이 같은 row를 수정하지 못하게 막거나 기다리게 한다.

Row lock은 특정 행에 대한 잠금이고, table lock은 테이블 전체 또는 큰 범위에 영향을 주는 잠금이다. Row lock은 동시성을 더 많이 허용하지만, 조건이 인덱스를 타지 못하거나 DB 구현에 따라 더 넓은 범위가 잠길 수 있다.

Shared lock은 보통 읽기 공유를 허용하고 쓰기를 막는 성격이며, exclusive lock은 다른 읽기/쓰기와 더 강하게 충돌한다. 실제 lock mode 이름과 호환성은 DB마다 다르므로 공식 문서를 확인해야 한다.

Lock wait는 필요한 lock을 얻을 때까지 기다리는 시간이다. API latency가 긴데 CPU가 낮다면 lock wait가 원인일 수 있다. Lock timeout을 설정하면 무한 대기를 피할 수 있다.

## 동작 원리

UPDATE나 DELETE는 대상 row에 lock을 건다. 같은 row를 다른 transaction이 수정하려 하면 먼저 lock을 가진 transaction이 commit/rollback할 때까지 기다린다.

`SELECT ... FOR UPDATE`는 읽는 시점에 row를 잠가 이후 update를 보호한다. 예를 들어 잔액 row를 읽고 여러 검증 후 update해야 한다면 먼저 row lock을 잡을 수 있다. 하지만 lock을 잡은 채 외부 API를 호출하면 대기 시간이 길어진다.

락은 transaction이 끝날 때 해제되는 경우가 많다. 따라서 transaction scope가 길수록 lock 보유 시간도 길어진다. 긴 transaction은 다른 요청의 latency와 deadlock 가능성을 높인다.

## 백엔드 실무 연결

재고 차감에서 row lock을 잡고 복잡한 계산을 수행할 수 있지만, 가능하면 단일 조건부 UPDATE가 더 단순하고 lock 보유 시간이 짧다.

관리자 배치가 대량 UPDATE를 수행하면 사용자 API의 row lock 대기를 만들 수 있다. 배치는 chunk 단위 transaction, 낮은 traffic 시간대 실행, lock timeout, skip locked 같은 전략을 검토한다.

`SELECT FOR UPDATE SKIP LOCKED`는 작업 큐 테이블에서 여러 worker가 서로 다른 작업을 가져갈 때 유용할 수 있다. 하지만 skip된 row가 계속 뒤로 밀리는 starvation 가능성도 고려한다.

## 예시

```sql
BEGIN;

SELECT balance
FROM accounts
WHERE account_id = 1
FOR UPDATE;

UPDATE accounts
SET balance = balance - 10000
WHERE account_id = 1;

COMMIT;
```

계좌 row를 잠근 뒤 잔액을 변경한다. transaction 안에서 수행되는 작업은 짧아야 한다.

## 흔한 실수

- lock을 잡은 채 외부 API를 호출한다.
  ```java
  @Transactional
  void pay() {
      accountRepository.findForUpdate(id);
      pgClient.approve(); // lock 보유 시간이 길어짐
  }
  ```
- 인덱스 없는 조건으로 대량 row를 잠근다.
  ```sql
  UPDATE orders SET status = 'EXPIRED' WHERE status = 'CREATED';
  ```
- lock wait와 slow query를 구분하지 않는다.
  ```text
  SQL 자체는 빠르지만 lock 대기 5초
  ```

## 체크 질문

1. Row lock과 table lock은 동시성에 어떤 차이를 만드는가?
2. `SELECT FOR UPDATE`는 어떤 상황에서 사용하고 어떤 위험이 있는가?
3. Lock wait가 API latency로 보일 때 어떤 지표를 확인해야 하는가?
4. Transaction scope가 길면 lock 관점에서 어떤 문제가 생기는가?

## 요약

DB 락은 동시 트랜잭션의 충돌을 제어해 정합성을 지킨다. Row lock, table lock, shared/exclusive lock, lock wait는 DB별 구현 차이를 가진다. 백엔드에서는 lock 보유 시간을 짧게 유지하고, 인덱스와 transaction boundary, timeout을 함께 설계해야 한다.

## 참고 출처

- [PostgreSQL Documentation - Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html): table/row lock mode와 lock 충돌 설명을 반영했다.
- [PostgreSQL Documentation - SELECT FOR UPDATE](https://www.postgresql.org/docs/current/sql-select.html): `FOR UPDATE`, `SKIP LOCKED` 등 locking clause를 반영했다.
- [MySQL 8.4 Reference Manual - InnoDB Locking Reads](https://dev.mysql.com/doc/refman/8.4/en/innodb-locking-reads.html): `SELECT ... FOR UPDATE`와 locking read 사용을 반영했다.

## 자체 검수

이 유닛은 row lock, table lock, shared lock, exclusive lock, lock wait, SELECT FOR UPDATE, SKIP LOCKED처럼 DB 락 전용 개념으로 구성했다. 예시도 계좌 row 잠금과 lock 보유 시간 문제라 낙관/비관 락 세부 유닛과 구별된다.
