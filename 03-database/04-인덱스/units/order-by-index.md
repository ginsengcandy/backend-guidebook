# ORDER BY와 인덱스

## 학습 목표

- 인덱스가 정렬된 구조라 ORDER BY를 줄이거나 없앨 수 있다는 점을 설명할 수 있다.
- sort operation, index order scan, mixed direction, LIMIT, tie-breaker를 이해한다.
- 백엔드 목록 API에서 정렬 조건과 인덱스를 함께 설계할 수 있다.

## 핵심 개념

ORDER BY는 결과 row를 특정 컬럼 순서로 정렬한다. 정렬 대상이 많으면 DB는 sort 작업을 수행하며 메모리와 temp file을 사용할 수 있다.

B-Tree 인덱스는 key가 정렬되어 있으므로 ORDER BY와 같은 순서로 scan하면 별도 sort를 피할 수 있다. PostgreSQL 문서는 B-tree 인덱스가 특정 정렬 순서를 제공할 수 있고, backward scan으로 반대 방향도 처리할 수 있다고 설명한다.

복합 ORDER BY는 인덱스 컬럼 순서와 방향이 중요하다. `ORDER BY created_at DESC, id DESC`는 두 컬럼 모두의 방향이 맞아야 안정적인 최신순 정렬과 커서 페이징에 도움이 된다.

LIMIT과 ORDER BY가 함께 있으면 인덱스 효과가 커진다. 정렬된 인덱스에서 앞 20개만 읽으면 전체 결과를 정렬할 필요가 줄어든다.

## 동작 원리

DB는 ORDER BY를 만족하기 위해 sort node를 추가하거나, 이미 정렬된 인덱스를 순서대로 읽는다. WHERE 조건으로 범위를 좁힌 뒤 인덱스 순서가 ORDER BY와 맞으면 효율적이다.

정렬 방향이 섞이면 단순 backward scan으로 해결되지 않을 수 있다. `(x ASC, y DESC)` 같은 인덱스 정의가 필요한 경우가 있다. DB별 지원과 계획을 확인한다.

ORDER BY에 tie-breaker가 없으면 같은 값 사이 순서가 안정적이지 않다. 페이징 API에서는 반드시 고유한 컬럼을 마지막 정렬 기준에 넣어야 중복/누락을 줄인다.

## 백엔드 실무 연결

최신 주문 목록은 `WHERE user_id=? ORDER BY created_at DESC, order_id DESC LIMIT 20`과 인덱스를 함께 설계한다. 인덱스가 없다면 DB가 사용자의 모든 주문을 정렬한 뒤 20개를 잘라야 할 수 있다.

관리자 화면에서 사용자가 임의 컬럼 정렬을 선택할 수 있으면 모든 정렬에 인덱스를 둘 수 없다. 자주 쓰는 정렬만 최적화하고, 나머지는 제한된 기간/필터와 함께 사용하게 한다.

정렬 기준이 비즈니스적으로 불안정하면 cursor pagination도 불안정하다. 예를 들어 `score`만 정렬하면 같은 score가 많은 경우 다음 페이지가 흔들린다.

## 예시

```sql
CREATE INDEX ix_orders_user_created_id
ON orders (user_id, created_at DESC, order_id DESC);

SELECT order_id, created_at
FROM orders
WHERE user_id = ?
ORDER BY created_at DESC, order_id DESC
LIMIT 20;
```

WHERE의 user_id equality와 ORDER BY의 created_at/order_id 방향이 인덱스 순서와 맞다.

## 흔한 실수

- ORDER BY 없이 페이지를 고정된 순서라고 믿는다.
  ```sql
  SELECT * FROM orders LIMIT 20;
  ```
- tie-breaker 없이 created_at만 정렬한다.
  ```sql
  ORDER BY created_at DESC
  ```
- 모든 UI 정렬 옵션에 인덱스를 무작정 만든다.
  ```sql
  -- name, email, grade, created_at, updated_at 조합 폭증
  ```

## 체크 질문

1. B-Tree 인덱스가 ORDER BY를 도울 수 있는 이유는 무엇인가?
2. LIMIT이 있는 최신순 목록에서 인덱스 정렬이 특히 유리한 이유는 무엇인가?
3. Tie-breaker가 없는 정렬이 페이징에서 위험한 이유는 무엇인가?
4. 사용자 임의 정렬 옵션이 많은 화면에서는 어떤 인덱스 전략이 필요한가?

## 요약

ORDER BY는 정렬 비용을 만들고, B-Tree 인덱스는 정렬된 key 순서로 이 비용을 줄일 수 있다. WHERE 조건, ORDER BY 컬럼/방향, LIMIT, tie-breaker를 함께 설계해야 한다. 백엔드 목록 API에서는 안정적인 정렬과 커서 페이징을 위해 고유 tie-breaker를 반드시 둔다.

## 참고 출처

- [PostgreSQL Documentation - Indexes and ORDER BY](https://www.postgresql.org/docs/current/indexes-ordering.html): B-tree 인덱스 scan 방향과 ORDER BY 최적화를 반영했다.
- [PostgreSQL Documentation - LIMIT and OFFSET](https://www.postgresql.org/docs/current/queries-limit.html): ORDER BY 없이 LIMIT 결과 순서가 보장되지 않는다는 점을 반영했다.
- [MySQL 8.4 Reference Manual - ORDER BY Optimization](https://dev.mysql.com/doc/refman/8.4/en/order-by-optimization.html): MySQL의 인덱스 기반 ORDER BY 최적화와 filesort 조건을 반영했다.

## 자체 검수

이 유닛은 ORDER BY, sort node, index order scan, backward scan, tie-breaker, LIMIT 정렬처럼 ORDER BY와 인덱스 전용 개념으로 구성했다. 예시도 사용자별 최신 주문 정렬 인덱스라 복합 인덱스 일반 유닛과 다르게 정렬 비용에 초점을 둔다.
