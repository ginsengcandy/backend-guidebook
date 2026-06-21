# 낙관적 락

## 학습 목표

- 낙관적 락이 충돌이 드물다는 가정 아래 version 비교로 갱신 충돌을 감지하는 방식임을 설명할 수 있다.
- `@Version`, version column, compare-and-swap style UPDATE, optimistic lock exception을 이해한다.
- 백엔드에서 상품 수정, 게시글 편집, 재고/포인트 갱신에 낙관적 락을 적용할지 판단할 수 있다.

## 핵심 개념

낙관적 락은 데이터 충돌이 자주 일어나지 않는다고 보고, 먼저 lock을 잡아 기다리기보다 update 시점에 충돌 여부를 확인하는 방식이다. 이름은 lock이지만 DB row lock을 오래 잡는 방식이 아니라 version 값 비교로 충돌을 감지하는 패턴에 가깝다.

대표 구현은 version column이다. row를 읽을 때 version도 함께 읽고, update할 때 `WHERE id = ? AND version = ?` 조건으로 갱신한다. 성공하면 version을 1 증가시킨다. 다른 transaction이 먼저 수정했다면 version이 달라져 affected row count가 0이 된다.

JPA는 `@Version` 필드를 통해 optimistic locking을 지원한다. 엔티티 flush 시 version 조건을 포함한 update를 수행하고, 충돌이 감지되면 `OptimisticLockException` 또는 Spring의 관련 예외로 전파될 수 있다.

## 동작 원리

사용자 A와 B가 같은 게시글 version 3을 읽었다고 하자. A가 먼저 수정하면 DB는 `WHERE post_id = 1 AND version = 3` update에 성공하고 version을 4로 만든다. B가 나중에 version 3 조건으로 update하면 row count가 0이므로 충돌을 감지한다.

낙관적 락은 충돌을 막는 것이 아니라 감지한다. 따라서 충돌이 발생하면 애플리케이션은 사용자에게 "다른 사용자가 먼저 수정했습니다"라고 알리거나, 최신 값을 다시 읽고 merge/retry해야 한다.

자동 재시도는 조심해야 한다. 사용자가 입력한 게시글 내용을 최신 값 위에 무조건 덮어쓰면 충돌 감지의 의미가 사라진다. 반면 counter 증가처럼 재시도가 안전한 작업은 제한된 횟수로 재시도할 수 있다.

## 백엔드 실무 연결

관리자 상품 정보 수정은 낙관적 락이 잘 맞는다. 여러 관리자가 동시에 같은 상품을 수정하는 빈도는 낮지만, 충돌 시 마지막 저장이 앞선 저장을 덮어쓰면 안 된다.

재고처럼 충돌이 매우 잦은 hot row에서는 낙관적 락 재시도가 폭증할 수 있다. 조건부 atomic UPDATE나 비관적 락, queueing, 재고 shard 전략을 검토한다.

API에서는 version을 ETag나 request field로 클라이언트에 전달할 수 있다. 클라이언트가 수정 요청에 version을 함께 보내면 서버는 오래된 화면에서 저장한 요청을 거부할 수 있다.

## 예시

```sql
UPDATE products
SET name = ?, price = ?, version = version + 1
WHERE product_id = ?
  AND version = ?;
```

affected row count가 0이면 대상이 없거나 version 충돌이 발생한 것이다. 애플리케이션은 최신 product를 다시 조회해 사용자에게 알려야 한다.

## 흔한 실수

- version 없이 마지막 저장이 이기게 둔다.
  ```sql
  UPDATE products SET name = ?, price = ? WHERE product_id = ?;
  ```
- 낙관적 락 충돌을 무조건 자동 재시도한다.
  ```java
  retry(() -> productService.updateName(command));
  ```
- version 값을 클라이언트에 전달하지 않아 오래된 수정 요청을 구분하지 못한다.
  ```json
  {"productId":1,"name":"new name"}
  ```

## 체크 질문

1. 낙관적 락은 충돌을 미리 막는가, update 시점에 감지하는가?
2. Version column을 사용하는 UPDATE의 WHERE 조건에는 무엇이 들어가야 하는가?
3. 사용자 편집 화면에서 낙관적 락 충돌을 자동 재시도하면 왜 위험한가?
4. 충돌이 잦은 hot row에는 낙관적 락이 왜 부적합할 수 있는가?

## 요약

낙관적 락은 version 비교로 동시 수정 충돌을 감지하는 방식이다. DB lock을 오래 잡지 않아 충돌이 드문 수정에 적합하지만, 충돌 발생 시 사용자 알림, merge, 재시도 정책이 필요하다. 백엔드에서는 상품/게시글 수정에는 잘 맞고, 재고 hot row에는 신중히 적용해야 한다.

## 참고 출처

- [Jakarta Persistence Specification - Version Fields](https://jakarta.ee/specifications/persistence/3.1/jakarta-persistence-spec-3.1): `@Version` 기반 optimistic locking 개념을 반영했다.
- [Hibernate ORM User Guide - Locking](https://docs.jboss.org/hibernate/orm/current/userguide/html_single/Hibernate_User_Guide.html#locking): Hibernate의 optimistic locking과 version 처리 관점을 반영했다.
- [Spring Data JPA Reference - Locking](https://docs.spring.io/spring-data/jpa/reference/jpa/locking.html): JPA repository에서 lock mode를 지정하는 Spring Data JPA 관점을 반영했다.

## 자체 검수

이 유닛은 optimistic lock, version column, `@Version`, affected row count, OptimisticLockException, stale update처럼 낙관적 락 전용 개념으로 구성했다. 예시도 version 조건 UPDATE라 비관적 락의 `SELECT FOR UPDATE`와 명확히 구분된다.
