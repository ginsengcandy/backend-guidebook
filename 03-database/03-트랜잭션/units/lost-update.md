# Lost Update

## 학습 목표

- Lost update가 두 트랜잭션의 갱신 중 하나가 덮어써져 사라지는 현상임을 설명할 수 있다.
- Read-modify-write 패턴이 왜 경쟁에 취약한지 이해한다.
- 백엔드에서 재고, 포인트, 좋아요 수, 잔액 갱신을 원자적 UPDATE나 락으로 보호할 수 있다.

## 핵심 개념

Lost update는 두 트랜잭션이 같은 값을 읽고 각각 계산한 뒤 저장하면서 한쪽 갱신이 사라지는 현상이다. 결과적으로 두 번 변경되어야 할 값이 한 번만 반영된다.

예를 들어 재고가 10개일 때 요청 A와 B가 동시에 10을 읽는다. A는 9로 계산해 저장하고, B도 자신이 읽은 10에서 1을 빼 9로 저장한다. 실제로는 2개가 팔렸지만 재고는 9가 되어 하나의 차감이 사라졌다.

Lost update는 read-modify-write 패턴에서 자주 발생한다. 애플리케이션이 값을 읽고 메모리에서 계산한 뒤 UPDATE로 새 값을 저장하면, 읽은 시점과 쓴 시점 사이에 다른 변경이 끼어들 수 있다.

## 동작 원리

가장 단순한 방어는 DB가 원자적으로 계산하게 하는 것이다. `UPDATE products SET stock = stock - 1 WHERE product_id = ? AND stock > 0`은 read와 write를 하나의 statement로 묶는다. DB는 해당 row update를 동시성 제어 아래 처리한다.

낙관적 락은 version 컬럼을 사용한다. update할 때 `WHERE id = ? AND version = ?` 조건을 넣고, row count가 0이면 다른 트랜잭션이 먼저 수정한 것으로 보고 재시도하거나 실패시킨다.

비관적 락은 읽을 때부터 `SELECT ... FOR UPDATE`로 row를 잠근다. 다른 트랜잭션은 같은 row를 수정하려면 기다려야 한다. 충돌이 자주 발생하고 재시도 비용이 큰 경우에 유용하지만 lock 대기와 deadlock 위험이 있다.

## 백엔드 실무 연결

재고 차감은 lost update의 대표 사례다. `findById`, Java에서 `stock--`, `save` 흐름은 ORM을 써도 경쟁에 취약할 수 있다. 조건부 update 또는 version 기반 optimistic lock을 사용한다.

좋아요 수, 조회 수 같은 counter는 정합성 요구에 따라 전략이 다르다. 정확해야 하면 원자적 update가 필요하고, 약간의 손실을 허용하면 비동기 집계나 Redis counter를 쓸 수 있다.

잔액과 포인트는 lost update가 금전 손실로 이어진다. 조건부 update, transaction, row lock, ledger table을 함께 사용해 "잔액 변경 기록"까지 남기는 설계가 안전하다.

## 예시

```sql
-- 안전한 재고 차감
UPDATE products
SET stock = stock - 1
WHERE product_id = 5
  AND stock >= 1;
```

애플리케이션은 affected row count가 1이면 차감 성공, 0이면 재고 부족 또는 대상 없음으로 처리한다. 값을 읽어 온 뒤 Java에서 계산하지 않는다.

## 흔한 실수

- 읽고 계산하고 저장하는 흐름을 안전하다고 믿는다.
  ```java
  Product p = repository.findById(id);
  p.setStock(p.getStock() - 1);
  repository.save(p);
  ```
- update row count를 확인하지 않는다.
  ```java
  jdbc.update(decreaseStockSql, productId);
  ```
- counter 성격이 다른 값을 같은 전략으로 처리한다.
  ```text
  조회 수와 포인트 잔액을 모두 best-effort counter처럼 처리
  ```

## 체크 질문

1. Lost update에서 "lost"되는 것은 무엇인가?
2. Read-modify-write 패턴이 동시 요청에 취약한 이유는 무엇인가?
3. `SET stock = stock - 1 WHERE stock >= 1`은 어떤 점에서 안전한가?
4. 낙관적 락과 비관적 락은 lost update를 각각 어떻게 막는가?

## 요약

Lost update는 같은 값을 동시에 읽고 갱신하면서 한쪽 변경이 덮어써져 사라지는 현상이다. 재고, 포인트, 잔액, counter에서 자주 문제가 된다. 원자적 UPDATE, affected row count 확인, optimistic lock, pessimistic lock으로 방어한다.

## 참고 출처

- [PostgreSQL Documentation - Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html): lost update와 isolation/serialization failure 관련 동시성 현상을 이해하는 배경으로 반영했다.
- [MySQL 8.4 Reference Manual - InnoDB Locking Reads](https://dev.mysql.com/doc/refman/8.4/en/innodb-locking-reads.html): `SELECT ... FOR UPDATE`와 locking read를 lost update 방어 설명에 반영했다.
- [Jakarta Persistence Specification - Version Fields](https://jakarta.ee/specifications/persistence/3.1/jakarta-persistence-spec-3.1): `@Version` 기반 optimistic locking 개념을 반영했다.

## 자체 검수

이 유닛은 lost update, read-modify-write, atomic UPDATE, affected row count, version column, stock decrement처럼 갱신 손실 전용 개념으로 구성했다. 예시도 재고 차감을 원자적 UPDATE로 처리하는 내용이라 dirty/non-repeatable/phantom read 유닛과 구별된다.
