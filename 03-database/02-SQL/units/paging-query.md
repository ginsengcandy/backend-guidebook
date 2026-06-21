# 페이징 쿼리

## 학습 목표

- LIMIT/OFFSET 페이징과 커서 기반 페이징의 차이를 설명할 수 있다.
- ORDER BY, tie-breaker, stable ordering, seek condition을 이해한다.
- 백엔드 목록 API에서 중복/누락 없는 페이지네이션을 설계할 수 있다.

## 핵심 개념

페이징은 큰 결과 집합을 한 번에 전부 반환하지 않고 일부만 반환하는 방식이다. SQL에서는 `LIMIT`과 `OFFSET`이 가장 흔한 기본 도구다. `LIMIT 20 OFFSET 40`은 앞의 40개를 건너뛰고 20개를 반환한다.

OFFSET 페이징은 구현이 쉽고 페이지 번호 UI와 잘 맞는다. 하지만 offset이 커질수록 DB가 앞의 row를 읽고 버려야 할 수 있어 느려진다. 또 새 데이터가 중간에 삽입되거나 삭제되면 페이지 이동 중 중복/누락이 생길 수 있다.

커서 기반 페이징은 마지막으로 본 row의 정렬 key를 기준으로 다음 페이지를 찾는다. `WHERE (created_at, id) < (?, ?)` 같은 seek condition을 사용한다. 무한 스크롤, 최신순 피드, 이벤트 목록에 적합하다.

Stable ordering은 페이징의 핵심이다. `ORDER BY created_at DESC`만 사용하면 같은 시각 row들의 순서가 불안정할 수 있다. `ORDER BY created_at DESC, order_id DESC`처럼 유일한 tie-breaker를 추가한다.

## 동작 원리

LIMIT/OFFSET은 정렬된 결과에서 일정 위치를 잘라낸다. ORDER BY가 없으면 DB는 row 순서를 보장하지 않는다. 같은 쿼리라도 실행 계획이나 데이터 변경에 따라 다른 순서가 나올 수 있다.

커서 페이징은 "다음 페이지의 시작점"을 조건으로 표현한다. 최신순이면 마지막 row보다 더 오래된 row를 가져온다. 복합 정렬에서는 첫 key가 같을 때 tie-breaker 조건까지 포함해야 한다.

페이징과 JOIN은 조심해야 한다. 1:N JOIN 결과에 LIMIT을 걸면 부모 개수가 아니라 JOIN row 개수로 잘린다. 부모 ID를 먼저 페이지로 자르고, 자식 데이터를 별도로 가져오는 전략이 안정적이다.

## 백엔드 실무 연결

관리자 화면의 3페이지, 4페이지 이동은 OFFSET이 편하다. 하지만 고객용 피드나 주문 내역 무한 스크롤은 cursor가 더 안정적이다. API 응답에는 `nextCursor`를 내려준다.

대량 테이블에서 `OFFSET 1000000`은 느릴 수 있다. 사용자가 깊은 페이지로 점프해야 하는 요구가 정말 필요한지, 검색 조건을 더 좁힐 수 있는지, 커서 방식으로 UX를 바꿀 수 있는지 검토한다.

페이징 total count는 별도 비용이다. 목록 20개를 가져오는 쿼리와 전체 count 쿼리는 다른 성능 특성을 가진다. 항상 total count를 보여줘야 하는지 UX 요구를 확인한다.

## 예시

```sql
-- 커서 기반 최신 주문 조회
SELECT order_id, created_at, status
FROM orders
WHERE user_id = ?
  AND (created_at, order_id) < (?, ?)
ORDER BY created_at DESC, order_id DESC
LIMIT 20;
```

마지막으로 본 `(created_at, order_id)`보다 뒤에 오는 주문 20개를 가져온다. 같은 created_at이 있어도 order_id가 tie-breaker로 순서를 안정화한다.

## 흔한 실수

- ORDER BY 없이 LIMIT만 사용한다.
  ```sql
  SELECT * FROM orders LIMIT 20;
  ```
- tie-breaker 없이 timestamp만 정렬한다.
  ```sql
  ORDER BY created_at DESC
  ```
- 1:N JOIN 결과에 바로 LIMIT을 건다.
  ```sql
  SELECT * FROM orders o JOIN order_lines l ON l.order_id = o.order_id LIMIT 20;
  ```

## 체크 질문

1. OFFSET이 커질수록 느려질 수 있는 이유는 무엇인가?
2. ORDER BY 없이 페이징하면 어떤 문제가 생기는가?
3. 커서 페이징에서 tie-breaker가 필요한 이유는 무엇인가?
4. JOIN 결과에 LIMIT을 걸 때 부모 row 기준 페이지가 깨지는 이유는 무엇인가?

## 요약

페이징 쿼리는 LIMIT/OFFSET 또는 커서 조건으로 큰 결과를 나눠 반환한다. 안정적인 ORDER BY와 유일한 tie-breaker가 없으면 중복과 누락이 생긴다. 백엔드에서는 UX 요구, deep paging 비용, total count 비용, JOIN 결과 shape를 함께 고려해야 한다.

## 참고 출처

- [PostgreSQL Documentation - LIMIT and OFFSET](https://www.postgresql.org/docs/current/queries-limit.html): LIMIT/OFFSET 동작과 ORDER BY 필요성을 반영했다.
- [PostgreSQL Documentation - SELECT](https://www.postgresql.org/docs/current/sql-select.html): ORDER BY, LIMIT, OFFSET SQL 구조를 반영했다.
- [MySQL 8.4 Reference Manual - SELECT](https://dev.mysql.com/doc/refman/8.4/en/select.html): MySQL SELECT의 LIMIT/OFFSET과 ORDER BY 사용을 반영했다.

## 자체 검수

이 유닛은 LIMIT, OFFSET, cursor pagination, seek condition, tie-breaker, stable ordering, deep paging처럼 페이징 쿼리 전용 개념으로 구성했다. 예시도 최신 주문 커서 조회라 조건 검색이나 인덱스 일반 유닛과 구별된다.
