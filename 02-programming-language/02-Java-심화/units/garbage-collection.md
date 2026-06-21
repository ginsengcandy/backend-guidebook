# Garbage Collection

## 학습 목표

- GC가 unreachable object를 찾아 heap을 회수하는 원리를 설명할 수 있다.
- GC root, young/old generation, minor/major/full GC, stop-the-world, pause time을 구분할 수 있다.
- 백엔드에서 allocation rate, memory leak, GC pause, collector 선택을 운영 지표와 연결할 수 있다.

## 핵심 개념

Garbage Collection은 더 이상 도달할 수 없는 객체의 heap 메모리를 자동으로 회수하는 JVM 기능이다. Java에는 `delete`가 없고, 객체가 GC root에서 더 이상 reachable하지 않으면 회수 대상이 된다.

GC root에는 thread stack의 local variable, static field, JNI reference, active thread 등이 포함될 수 있다. 어떤 객체가 root에서 참조 그래프로 이어져 있으면 사용하지 않는 것처럼 보여도 회수되지 않는다. memory leak은 "객체를 잃어버림"이 아니라 "불필요한 객체를 계속 참조함"인 경우가 많다.

Generational GC는 대부분 객체가 짧게 산다는 가정을 이용한다. Young generation에서 새 객체를 만들고, 여러 번 살아남은 객체가 old generation으로 이동한다. Minor GC는 young 중심, major/full GC는 old나 전체 heap을 더 깊게 다룬다.

Stop-the-world는 GC 작업 중 애플리케이션 thread가 멈추는 구간이다. 최신 collector는 concurrent 작업을 늘려 pause를 줄이려 하지만, 모든 비용이 사라지는 것은 아니다. Throughput, latency, memory overhead 사이 trade-off가 있다.

## 동작 원리

객체가 할당되면 대개 thread-local allocation buffer나 young generation에 빠르게 배치된다. Young 영역이 차면 minor GC가 살아 있는 객체를 찾고, 죽은 객체 공간을 회수한다. 살아남은 객체는 survivor 영역을 거치거나 old 영역으로 승격된다.

Old generation에 살아 있는 객체가 많고 fragment가 생기면 더 비싼 GC가 필요하다. Mark 단계는 reachable object를 표시하고, sweep/compact 단계는 죽은 객체를 제거하거나 살아 있는 객체를 모아 연속 공간을 만든다.

G1 GC는 heap을 region으로 나누고 회수 효과가 큰 region을 우선 수집한다. ZGC/Shenandoah는 낮은 pause를 목표로 concurrent 작업을 더 많이 수행한다. collector 선택은 Java 버전, heap 크기, latency 요구사항, CPU 여유에 따라 달라진다.

## 백엔드 실무 연결

GC 문제는 `OutOfMemoryError`만이 아니다. Heap은 충분해도 allocation rate가 높으면 minor GC가 자주 발생해 CPU를 먹는다. Old 영역이 계속 증가하면 leak이나 cache eviction 정책을 의심한다.

API p99 latency가 주기적으로 튄다면 GC pause와 시간대를 맞춰본다. GC log, APM pause metric, `jstat -gc`, `jcmd GC.heap_info`가 출발점이다.

무제한 in-memory cache는 GC의 적이다. 객체가 static map이나 singleton cache에서 계속 참조되면 unreachable이 되지 않는다. Caffeine 같은 cache를 쓰더라도 maximumSize, expireAfterWrite 같은 eviction 정책이 필요하다.

## 예시

```bash
java -Xms1g -Xmx1g -Xlog:gc*:file=gc.log:time,uptime,level,tags -jar app.jar
jstat -gc <pid> 1s
jcmd <pid> GC.heap_dump heap.hprof
```

GC log는 pause 시간, heap before/after, collector 동작을 보여준다. Heap dump는 어떤 객체가 참조를 붙잡고 있는지 확인하는 데 사용한다.

## 흔한 실수

- `System.gc()`로 운영 메모리 문제를 해결하려 한다.
  ```java
  System.gc(); // full GC 유도 가능, 근본 원인 해결 아님
  ```
- cache에 최대 크기와 만료 정책을 두지 않는다.
  ```java
  static final Map<String, User> CACHE = new HashMap<>();
  ```
- GC pause와 API latency를 따로 본다.
  ```text
  p99 spike 12:00:03, GC pause 12:00:03.120
  ```

## 체크 질문

1. GC root에서 reachable하다는 말은 무엇인가?
2. Memory leak이 Java에서 "불필요한 참조 유지"로 나타나는 이유는 무엇인가?
3. Young generation과 old generation은 어떤 객체 수명 가정을 이용하는가?
4. GC pause와 allocation rate는 API latency에 어떻게 영향을 줄 수 있는가?

## 요약

GC는 unreachable object를 찾아 heap을 자동 회수한다. Root reachability, generation, allocation rate, promotion, stop-the-world pause가 핵심이다. 백엔드에서는 GC log와 heap dump를 통해 leak, 과도한 할당, pause spike를 분석하고 cache/객체 생성 패턴을 조정해야 한다.

## 참고 출처

- [Oracle HotSpot VM Garbage Collection Tuning Guide](https://docs.oracle.com/en/java/javase/21/gctuning/index.html): Java 21 GC 개념, collector, pause/throughput trade-off를 반영했다.
- [JVM Specification SE 21 - Heap](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-2.html#jvms-2.5.3): heap이 객체/배열 저장 영역이며 GC 대상임을 반영했다.
- [Garbage-first collector - Wikipedia](https://en.wikipedia.org/wiki/Garbage-first_collector): G1이 region 기반으로 garbage-first 수집을 목표로 한다는 배경을 반영했다.

## 자체 검수

이 유닛은 GC root, reachable, young/old generation, minor GC, full GC, stop-the-world, allocation rate, G1처럼 GC 전용 용어로 구성했다. 흔한 실수도 `System.gc`, 무제한 cache, GC pause와 p99 비교처럼 GC 운영에 직접 연결된다.
