# Phantom Read

## 학습 목표

- Phantom read가 같은 조건으로 다시 조회했을 때 새 row가 나타나거나 사라지는 현상임을 설명할 수 있다.
- Row 반복 읽기 문제와 range predicate 반복 조회 문제를 구분할 수 있다.
- 백엔드에서 정원 제한, 쿠폰 발급 수량, 중복 예약 같은 범위 조건 경쟁을 방어할 수 있다.

## 핵심 개념

Phantom read는 한 트랜잭션이 같은 조건으로 여러 번 조회했을 때, 다른 트랜잭션이 insert/delete한 row 때문에 결과 집합이 달라지는 현상이다. Non-repeatable read가 같은 row의 값 변경에 초점을 둔다면, phantom read는 조건에 맞는 row 집합의 변화에 초점을 둔다.

예를 들어 트랜잭션 A가 특정 강의의 신청자 수를 조회해 99명이라고 판단했다. 정원 100명이라 한 명을 더 등록하려는 사이, 트랜잭션 B도 신청자를 insert하고 commit했다. A가 다시 같은 조건으로 count하면 100명 또는 101명이 될 수 있다. 처음에는 없던 row가 조건 범위에 "phantom"처럼 나타난 것이다.

Phantom은 range predicate와 밀접하다. `WHERE room_id = 1 AND start_at < ? AND end_at > ?`처럼 일정 범위에 겹치는 예약이 있는지 검사한 뒤 insert하는 경우, 다른 트랜잭션이 같은 범위에 새 row를 넣을 수 있다.

## 동작 원리

READ COMMITTED에서는 statement마다 새 committed data를 볼 수 있으므로 phantom이 가능하다. REPEATABLE READ와 SERIALIZABLE의 phantom 처리 방식은 DB 구현마다 다르다. PostgreSQL은 REPEATABLE READ에서 phantom read를 허용하지 않는다고 문서화하지만, SQL 표준 표와 DB 구현은 차이가 있을 수 있다.

Lock 기반 구현에서는 range lock이나 predicate lock으로 조건 범위에 새 row가 들어오는 것을 막을 수 있다. MySQL InnoDB는 next-key lock을 통해 특정 isolation/locking read에서 gap insert를 제어한다.

MVCC 기반 snapshot은 같은 트랜잭션 안에서 같은 snapshot을 보게 해 phantom을 감춘다. 하지만 동시에 실행된 두 트랜잭션이 각각 "조건을 만족하는 row가 없다"고 보고 insert하는 write skew 문제는 별도 방어가 필요할 수 있다.

## 백엔드 실무 연결

쿠폰 선착순 100장 발급에서 `SELECT COUNT(*)` 후 100 미만이면 INSERT하는 방식은 경쟁에 취약하다. 동시에 여러 요청이 99를 보고 모두 insert할 수 있다. 발급 row에 unique constraint를 두거나, 쿠폰 재고 row를 조건부 UPDATE로 차감하거나, SERIALIZABLE/retry를 검토한다.

회의실 예약에서 겹치는 예약이 없는지 SELECT한 뒤 INSERT하면 phantom 문제가 생길 수 있다. PostgreSQL에서는 exclusion constraint 같은 DB 기능을 활용하거나, 범위 잠금/직렬화/retry 전략을 선택해야 한다.

정원 제한은 aggregate count보다 단일 counter row 업데이트가 더 안전할 때가 많다. `remaining_count > 0` 조건으로 update하고 row count를 확인하면 phantom row count 경쟁을 줄일 수 있다.

## 예시

```sql
-- 위험한 패턴
BEGIN;
SELECT COUNT(*)
FROM coupon_issues
WHERE coupon_id = 10;

-- count가 100 미만이라고 판단
INSERT INTO coupon_issues(coupon_id, user_id)
VALUES (10, 77);
COMMIT;
```

동시에 여러 트랜잭션이 같은 count를 보고 insert하면 발급 수량을 초과할 수 있다.

## 흔한 실수

- COUNT 후 INSERT를 원자적이라고 생각한다.
  ```sql
  SELECT COUNT(*) FROM seats WHERE event_id = ?;
  INSERT INTO seats(event_id, user_id) VALUES (?, ?);
  ```
- 같은 row만 잠그면 범위 insert도 막힌다고 믿는다.
  ```sql
  SELECT * FROM reservations WHERE room_id = 1 FOR UPDATE;
  ```
- DB별 REPEATABLE READ phantom 보장 차이를 확인하지 않는다.
  ```sql
  SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
  ```

## 체크 질문

1. Phantom read와 non-repeatable read는 각각 무엇이 바뀌는 현상인가?
2. COUNT 후 INSERT 패턴이 정원 제한에서 위험한 이유는 무엇인가?
3. Range predicate에 새 row가 들어오는 문제를 막으려면 어떤 전략을 고려할 수 있는가?
4. DB별 isolation 구현 차이가 phantom read 이해에 중요한 이유는 무엇인가?

## 요약

Phantom read는 같은 조건을 반복 조회했을 때 결과 row 집합이 달라지는 현상이다. 정원 제한, 쿠폰 발급, 예약 중복 검사처럼 조건 범위를 확인한 뒤 insert하는 백엔드 use case에서 특히 위험하다. 조건부 counter update, unique/exclusion constraint, range lock, SERIALIZABLE/retry 같은 방어가 필요하다.

## 참고 출처

- [PostgreSQL Documentation - Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html): phantom read 정의와 PostgreSQL isolation level별 허용 여부를 반영했다.
- [MySQL 8.4 Reference Manual - InnoDB Transaction Isolation Levels](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html): InnoDB next-key lock과 range/gap locking 관련 isolation 동작을 반영했다.
- [PostgreSQL Documentation - Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html): row/table lock과 동시성 제어의 한계를 설명하는 데 반영했다.

## 자체 검수

이 유닛은 phantom read, range predicate, COUNT 후 INSERT, next-key lock, predicate/range locking, write skew처럼 phantom 현상 전용 개념으로 구성했다. 예시도 쿠폰 발급 수량 경쟁이라 같은 row 값 변경을 다루는 non-repeatable read와 다르다.
