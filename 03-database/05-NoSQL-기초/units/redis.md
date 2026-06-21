# Redis

## 학습 목표

- Redis가 in-memory data structure store이며 key-value 이상의 자료구조를 제공한다는 점을 설명할 수 있다.
- TTL, eviction, persistence, replication, atomic command를 이해한다.
- 백엔드에서 캐시, 세션, rate limit, 분산 락 유사 패턴에 Redis를 사용할 때의 위험을 판단할 수 있다.

## 핵심 개념

Redis는 메모리 기반 data structure server다. 단순 key-value뿐 아니라 String, Hash, List, Set, Sorted Set, Stream 같은 자료구조를 제공한다. 공식 문서는 Redis를 in-memory data structure store로 설명하며 cache, database, message broker, streaming engine 용도로 쓸 수 있다고 정리한다.

Redis key에는 TTL을 줄 수 있다. TTL이 지나면 key는 만료된다. 캐시에는 유용하지만, 중요한 원장 데이터를 TTL key에만 저장하면 데이터가 사라질 수 있다.

메모리는 유한하다. maxmemory와 eviction policy를 설정하면 메모리 한도 도달 시 어떤 key를 제거할지 결정한다. `allkeys-lru`, `volatile-ttl` 같은 정책은 데이터 보존 의미가 다르다.

Redis는 RDB snapshot과 AOF 같은 persistence 옵션을 제공하지만, 설정에 따라 장애 시 일부 데이터 손실이 가능하다. "Redis를 썼다"와 "강한 durability를 얻었다"는 같은 말이 아니다.

## 동작 원리

대부분 Redis 명령은 단일 스레드 event loop에서 순차적으로 실행되어 개별 명령의 atomicity가 단순하다. `INCR`, `SET NX EX`, `HSET` 같은 명령은 race condition을 줄이는 데 유용하다.

캐시 aside 패턴에서는 애플리케이션이 먼저 Redis를 조회하고, miss면 DB를 조회한 뒤 Redis에 저장한다. 이때 TTL, cache stampede, stale data, negative caching을 설계해야 한다.

Replication은 read scaling과 장애 대비에 쓰이지만 replica lag가 있을 수 있다. Redis Cluster는 key slot 기준으로 데이터를 나누며, multi-key command는 같은 hash slot 제약을 받을 수 있다.

## 백엔드 실무 연결

로그인 세션을 Redis에 저장하면 여러 서버 인스턴스가 세션을 공유할 수 있다. 하지만 Redis 장애 시 로그인 전체가 영향을 받을 수 있으므로 timeout, fallback, 재로그인 정책이 필요하다.

Rate limit은 `INCR`와 `EXPIRE`로 구현할 수 있지만, 원자적으로 묶지 않으면 expire 누락 key가 생길 수 있다. Lua script나 적절한 atomic command 조합을 검토한다.

분산 락은 `SET key value NX PX`가 기본이지만, lock 만료, 소유자 확인, clock, network partition 문제를 이해해야 한다. 중요한 금전 transaction을 Redis lock만 믿고 처리하는 것은 위험하다.

## 예시

```text
SET session:abc123 '{"userId":42}' EX 1800
GET session:abc123

INCR rate:user:42:20260616T1500
EXPIRE rate:user:42:20260616T1500 60
```

세션 key는 30분 TTL을 가지고, rate limit key는 분 단위 카운터로 쓸 수 있다. 단, `INCR`와 `EXPIRE`를 원자적으로 묶는 전략이 필요하다.

## 흔한 실수

- Redis를 영구 저장소처럼 사용하면서 persistence/복구 정책을 검토하지 않는다.
  ```text
  SET payment:ledger:1 ...
  ```
- TTL 없는 캐시 key를 무제한 만든다.
  ```text
  SET product:detail:123 ...
  ```
- lock value 검증 없이 삭제한다.
  ```text
  DEL lock:order:1
  ```

## 체크 질문

1. Redis가 단순 key-value store보다 넓은 이유는 어떤 자료구조 때문인가?
2. TTL과 eviction policy는 데이터 보존 의미에 어떤 영향을 주는가?
3. Cache aside 패턴에서 stampede와 stale data는 어떻게 생기는가?
4. Redis 기반 분산 락을 사용할 때 lock value 검증이 필요한 이유는 무엇인가?

## 요약

Redis는 메모리 기반 data structure store로 캐시, 세션, rate limit, queue-like 구조에 자주 쓰인다. TTL, eviction, persistence, replication, atomic command를 이해해야 운영 위험을 줄일 수 있다. 백엔드에서는 Redis를 빠른 보조 저장소로 쓰되, durability와 정합성 요구를 명확히 구분해야 한다.

## 참고 출처

- [Redis Documentation - Redis data types](https://redis.io/docs/latest/develop/data-types/): Redis 자료구조 종류와 사용 모델을 반영했다.
- [Redis Documentation - Key expiration](https://redis.io/docs/latest/commands/expire/): TTL과 expire 동작을 반영했다.
- [Redis Documentation - Persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/): RDB/AOF persistence와 durability trade-off를 반영했다.

## 자체 검수

이 유닛은 Redis, TTL, eviction, RDB/AOF, INCR, SET NX, replication, cache aside처럼 Redis 전용 개념으로 구성했다. 예시도 세션과 rate limit 명령이라 MongoDB나 일반 Key-Value 유닛과 구별된다.
