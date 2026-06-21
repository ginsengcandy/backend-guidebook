# 캐시 저장소와 영속 저장소의 차이

## 학습 목표

- 캐시 저장소와 영속 저장소의 목적, 정합성, 장애 처리 차이를 설명할 수 있다.
- cache miss, stale cache, invalidation, write-through, cache-aside를 이해한다.
- 백엔드에서 Redis cache와 RDB source of truth를 혼동하지 않을 수 있다.

## 핵심 개념

캐시는 원본 데이터 접근을 빠르게 하기 위해 복사본을 저장하는 계층이다. 원본(source of truth)은 보통 RDB나 durable storage다. 캐시는 없어져도 원본에서 다시 만들 수 있어야 한다.

영속 저장소는 장애 이후에도 데이터를 보존해야 하는 저장소다. 주문, 결제, 정산, 회원 계정 같은 핵심 데이터는 durability와 backup/restore가 중요하다.

Cache miss는 캐시에 값이 없어서 원본을 조회하는 상황이다. Stale cache는 원본은 바뀌었는데 캐시에 이전 값이 남은 상황이다. Invalidation은 원본 변경 후 캐시를 지우거나 갱신하는 전략이다.

## 동작 원리

Cache-aside는 애플리케이션이 캐시를 먼저 보고, miss면 DB를 조회해 캐시에 채우는 패턴이다. 구현이 단순하지만 stampede와 stale data를 조심해야 한다.

Write-through는 쓰기 시 캐시와 원본을 함께 갱신한다. 읽기 일관성은 좋아질 수 있지만 write latency가 늘고 실패 처리 순서가 복잡해진다.

TTL은 stale data를 제한하는 안전장치다. 하지만 TTL이 짧으면 miss가 늘고, 길면 오래된 데이터가 오래 남는다. 데이터 변경 빈도와 stale 허용 범위에 맞춘다.

## 백엔드 실무 연결

상품 상세 캐시는 DB 부하를 줄일 수 있다. 상품 정보 변경 시 해당 product cache를 삭제하고, TTL을 둬 invalidation 누락의 피해를 제한한다.

결제 승인 결과의 원장은 캐시가 아니라 영속 저장소에 저장해야 한다. Redis에만 저장하고 eviction이나 장애로 사라지면 정산 불일치가 생긴다.

세션은 캐시와 영속 사이에 있다. 사용자가 다시 로그인할 수 있고 TTL이 있는 데이터라 Redis에 적합하지만, Redis 장애가 서비스 전체 인증 장애로 번질 수 있어 HA와 fallback이 필요하다.

## 예시

```java
Product getProduct(long id) {
    String key = "product:" + id;
    Product cached = redis.get(key);
    if (cached != null) return cached;

    Product product = productRepository.getById(id);
    redis.set(key, product, Duration.ofMinutes(10));
    return product;
}
```

캐시는 읽기 최적화 계층이다. DB가 source of truth이고 Redis 값은 재생성 가능한 복사본이어야 한다.

## 흔한 실수

- 캐시에만 중요한 데이터를 저장한다.
  ```text
  SET payment:approved:1 true
  ```
- 원본 변경 후 캐시 무효화를 잊는다.
  ```java
  productRepository.save(product);
  // DEL product:{id} 누락
  ```
- TTL을 무조건 길게 잡는다.
  ```text
  SET product:1 ... EX 86400
  ```

## 체크 질문

1. 캐시와 source of truth의 가장 중요한 차이는 무엇인가?
2. Cache-aside 패턴에서 cache stampede는 어떻게 생기는가?
3. TTL은 stale data와 cache miss 사이에서 어떤 trade-off를 만드는가?
4. 결제 원장을 캐시에만 저장하면 어떤 장애가 생길 수 있는가?

## 요약

캐시는 빠른 읽기를 위한 재생성 가능한 복사본이고, 영속 저장소는 데이터 보존과 복구의 기준이다. Cache miss, stale cache, invalidation, TTL, write-through/cache-aside를 이해해야 한다. 백엔드에서는 Redis를 source of truth로 착각하지 않고 데이터 중요도에 맞춰 저장소를 선택해야 한다.

## 참고 출처

- [Redis Documentation - Caching](https://redis.io/solutions/caching/): Redis를 cache로 사용하는 패턴과 TTL 관점을 반영했다.
- [AWS Architecture Blog - Caching challenges and strategies](https://aws.amazon.com/caching/): cache-aside, write-through 등 캐싱 전략 배경을 반영했다.
- [Redis Documentation - Eviction](https://redis.io/docs/latest/develop/reference/eviction/): maxmemory와 eviction policy가 캐시 데이터 보존에 미치는 영향을 반영했다.

## 자체 검수

이 유닛은 cache miss, stale cache, invalidation, source of truth, cache-aside, write-through, TTL trade-off처럼 캐시/영속 저장소 차이 전용 개념으로 구성했다. 예시도 상품 캐시와 결제 원장 대비라 Redis 제품 유닛과 구별된다.
