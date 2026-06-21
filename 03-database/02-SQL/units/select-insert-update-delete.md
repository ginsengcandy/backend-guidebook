# SELECT / INSERT / UPDATE / DELETE

## 학습 목표

- SELECT, INSERT, UPDATE, DELETE가 각각 읽기, 생성, 수정, 삭제를 담당한다는 점을 설명할 수 있다.
- WHERE, projection, RETURNING, affected row count, transaction의 관계를 이해한다.
- 백엔드에서 CRUD 쿼리를 안전하게 작성하고 실수로 대량 변경을 만드는 상황을 피할 수 있다.

## 핵심 개념

SELECT는 테이블에서 행을 읽는 명령이다. `SELECT *`는 모든 컬럼을 가져오고, `SELECT order_id, status`처럼 필요한 컬럼만 projection할 수도 있다. 백엔드에서는 네트워크 전송량, ORM mapping 비용, 인덱스만으로 처리 가능한 covering 여부 때문에 필요한 컬럼만 조회하는 습관이 중요하다.

INSERT는 새 행을 추가한다. 컬럼 목록을 명시하면 schema 변경에 조금 더 안전하다. PostgreSQL은 `INSERT ... RETURNING`을 지원해 생성된 기본키나 계산된 컬럼을 바로 받을 수 있다. MySQL은 `LAST_INSERT_ID()`나 generated key 반환 방식을 사용한다.

UPDATE는 기존 행의 컬럼 값을 변경한다. DELETE는 기존 행을 제거한다. 둘 다 WHERE 조건이 빠지면 테이블 전체에 영향을 줄 수 있다. 운영 환경에서는 affected row count를 확인하고, 중요한 변경은 transaction 안에서 검증한 뒤 commit한다.

DELETE에는 물리 삭제와 논리 삭제가 있다. 물리 삭제는 row를 제거하고, 논리 삭제는 `deleted_at`, `is_deleted` 같은 컬럼을 갱신한다. 감사, 복구, 참조 무결성이 필요한 서비스에서는 논리 삭제가 더 적합할 수 있다.

## 동작 원리

SELECT의 논리적 처리 흐름은 FROM에서 대상 row set을 만들고, WHERE로 행을 거르고, SELECT projection을 만들고, ORDER BY/LIMIT을 적용하는 식으로 이해할 수 있다. 실제 실행 순서는 optimizer가 바꿀 수 있지만, SQL 의미를 읽을 때 이 흐름이 도움이 된다.

INSERT는 제약조건을 확인한다. NOT NULL, UNIQUE, FOREIGN KEY, CHECK를 위반하면 실패한다. 여러 row INSERT 중 하나가 실패했을 때 statement 또는 transaction이 어떻게 처리되는지는 DB와 설정, transaction 경계에 따라 확인해야 한다.

UPDATE는 조건에 맞는 row를 잠그고 값을 바꾼다. 같은 row를 다른 transaction이 수정 중이면 lock 대기가 발생할 수 있다. DELETE도 row lock과 foreign key referential action의 영향을 받는다.

## 백엔드 실무 연결

API 수정 요청에서는 UPDATE 후 affected row count가 0인지 확인해야 한다. 0이면 대상 row가 없거나 권한 조건에 맞지 않는 것이다. 그냥 성공 응답을 보내면 사용자는 수정된 줄 알지만 DB는 바뀌지 않는다.

삭제 API는 물리 삭제인지 논리 삭제인지 명확해야 한다. 주문, 결제, 정산 데이터는 감사와 회계 이유로 물리 삭제가 부적절할 수 있다. 대신 `deleted_at`을 채우고 조회 조건에서 제외한다.

INSERT는 중복 요청과 함께 설계한다. 결제 생성처럼 중복되면 안 되는 요청은 unique key나 idempotency key를 함께 저장해야 한다.

## 예시

```sql
INSERT INTO orders (order_id, user_id, status, created_at)
VALUES (1001, 10, 'CREATED', now())
RETURNING order_id, created_at;

UPDATE orders
SET status = 'CANCELED', canceled_at = now()
WHERE order_id = 1001
  AND status = 'CREATED';

DELETE FROM cart_items
WHERE user_id = 10
  AND product_id = 5;
```

UPDATE는 상태 조건을 함께 둬 이미 배송된 주문이 실수로 취소되지 않게 한다. 애플리케이션은 UPDATE row count가 1인지 확인해야 한다.

## 흔한 실수

- UPDATE/DELETE에 WHERE를 빼먹는다.
  ```sql
  UPDATE users SET grade = 'VIP';
  ```
- 필요한 컬럼만 조회하지 않고 항상 `*`를 쓴다.
  ```sql
  SELECT * FROM orders WHERE order_id = ?;
  ```
- affected row count를 무시한다.
  ```java
  jdbc.update(sql, id);
  return ResponseEntity.ok().build();
  ```

## 체크 질문

1. SELECT에서 projection을 명시하면 어떤 운영상 이점이 있는가?
2. UPDATE 후 affected row count가 0이면 어떤 상황을 의심해야 하는가?
3. 물리 삭제와 논리 삭제는 각각 어떤 요구사항에 어울리는가?
4. INSERT 시 unique constraint 오류를 API에서 어떻게 해석할 수 있는가?

## 요약

SELECT, INSERT, UPDATE, DELETE는 SQL CRUD의 기본이다. 백엔드에서는 필요한 컬럼만 조회하고, 생성 시 제약조건을 활용하며, 수정/삭제에는 WHERE와 affected row count를 반드시 확인해야 한다. 삭제 방식과 transaction boundary는 도메인 요구사항에 맞춰 정한다.

## 참고 출처

- [PostgreSQL Documentation - SELECT](https://www.postgresql.org/docs/current/sql-select.html): SELECT의 projection, WHERE, ORDER BY, LIMIT 등 기본 구조를 반영했다.
- [PostgreSQL Documentation - INSERT](https://www.postgresql.org/docs/current/sql-insert.html): INSERT 컬럼 목록과 RETURNING 사용을 반영했다.
- [PostgreSQL Documentation - UPDATE](https://www.postgresql.org/docs/current/sql-update.html): WHERE 조건과 RETURNING, 업데이트 대상 row 개념을 반영했다.

## 자체 검수

이 유닛은 SELECT, INSERT, UPDATE, DELETE, projection, RETURNING, affected row count, logical delete처럼 CRUD SQL 전용 개념으로 구성했다. 예시도 주문 생성/취소/장바구니 삭제라 JOIN이나 집계 쿼리 유닛에 그대로 붙일 수 없다.
