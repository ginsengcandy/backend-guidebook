# 동시성 프로그래밍

## 학습 목표

- thread safety, race condition, visibility, atomicity, happens-before를 Java 코드로 설명할 수 있다.
- `synchronized`, `volatile`, atomic class, concurrent collection의 역할을 구분할 수 있다.
- 백엔드 singleton bean, shared cache, request handler에서 동시성 버그를 예방할 수 있다.

## 핵심 개념

Java 동시성 프로그래밍은 여러 스레드가 같은 프로세스 안에서 동시에 실행될 때의 안전성을 다룬다. Thread safety는 여러 스레드가 동시에 접근해도 객체의 invariant가 깨지지 않는 성질이다.

Race condition은 실행 순서에 따라 결과가 달라지는 상황이다. `count++`는 읽기, 증가, 쓰기의 조합이므로 atomic하지 않다. 두 스레드가 동시에 실행하면 증가가 하나 사라지는 lost update가 가능하다.

Visibility는 한 스레드가 쓴 값을 다른 스레드가 언제 볼 수 있는가의 문제다. `volatile`은 변수 읽기/쓰기에 visibility와 ordering 보장을 제공하지만, 복합 연산을 atomic하게 만들지는 않는다.

Happens-before는 Java Memory Model에서 한 작업의 결과가 다른 작업에 보장되어 보이는 관계다. `synchronized` unlock/lock, volatile write/read, thread start/join 등이 happens-before를 만든다.

## 동작 원리

`synchronized`는 monitor를 획득해 임계 구역에 한 스레드만 들어가게 한다. 또한 unlock 이후 같은 monitor를 lock한 스레드에게 이전 쓰기가 보이도록 visibility도 제공한다.

Atomic class는 CAS(compare-and-set) 같은 CPU 원자 연산을 이용해 lock 없이 특정 변수 갱신을 안전하게 수행한다. `AtomicLong.incrementAndGet()`은 counter 증가에 적합하지만, 여러 변수의 일관성을 함께 지키려면 lock이나 더 큰 설계가 필요하다.

Concurrent collection은 내부 동기화 전략으로 동시 접근을 처리한다. `ConcurrentHashMap`의 단일 `putIfAbsent`, `computeIfAbsent`는 원자적이지만, map에서 꺼낸 mutable value를 수정하는 것은 별도 안전성이 필요하다.

## 백엔드 실무 연결

Spring singleton bean은 여러 요청 스레드가 공유한다. 필드에 요청별 상태를 저장하면 사용자 A의 값이 사용자 B 요청에 보일 수 있다. 상태 없는 service나 불변 의존성을 기본으로 둔다.

In-memory rate limiter, local cache, deduplication set은 동시 접근을 고려해야 한다. 단일 JVM 안에서는 concurrent collection이 도움이 되지만, 여러 서버 인스턴스가 있으면 Redis/DB 같은 외부 원자성이 필요하다.

ThreadLocal은 요청 context 저장에 쓰이지만 thread pool 환경에서 cleanup이 중요하다. 제거하지 않으면 다음 요청이 이전 요청 context를 볼 수 있고, 값이 오래 살아 memory leak이 될 수 있다.

## 예시

```java
import java.util.concurrent.atomic.AtomicLong;

class RequestCounter {
    private final AtomicLong count = new AtomicLong();

    long increment() {
        return count.incrementAndGet();
    }
}
```

요청 수 같은 단일 counter에는 AtomicLong이 적합하다. 하지만 계좌 잔액과 거래 내역을 함께 바꾸는 복합 invariant에는 더 큰 transaction이 필요하다.

## 흔한 실수

- `volatile`로 복합 연산까지 안전해진다고 믿는다.
  ```java
  volatile int count;
  count++; // atomic하지 않음
  ```
- singleton bean에 요청 상태를 둔다.
  ```java
  private String currentUserEmail;
  ```
- ThreadLocal을 지우지 않는다.
  ```java
  USER_ID.set(id);
  // finally { USER_ID.remove(); } 누락
  ```

## 체크 질문

1. Atomicity와 visibility는 어떤 점에서 다른가?
2. `synchronized`가 mutual exclusion 외에 제공하는 효과는 무엇인가?
3. `ConcurrentHashMap`을 써도 안전하지 않을 수 있는 복합 작업 예시는 무엇인가?
4. ThreadLocal cleanup이 thread pool에서 중요한 이유는 무엇인가?

## 요약

Java 동시성은 thread safety, race condition, visibility, atomicity, happens-before를 다룬다. `synchronized`, `volatile`, atomic class, concurrent collection은 서로 다른 문제를 해결한다. 백엔드에서는 singleton scope, local cache, ThreadLocal, 분산 환경 원자성을 함께 고려해야 한다.

## 참고 출처

- [Oracle Java Tutorial - Concurrency](https://docs.oracle.com/javase/tutorial/essential/concurrency/index.html): Java thread, synchronization, immutable/concurrent 개념을 반영했다.
- [Oracle Java 21 AtomicLong](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/AtomicLong.html): atomic counter 예시와 원자 갱신 설명을 반영했다.
- [Oracle Java 21 ConcurrentHashMap](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html): concurrent map의 thread-safe retrieval/update 특성을 반영했다.

## 자체 검수

이 유닛은 thread safety, race condition, visibility, atomicity, happens-before, volatile, AtomicLong, ThreadLocal처럼 Java 동시성 전용 개념으로 구성했다. 흔한 실수도 volatile 증가, singleton field, ThreadLocal cleanup이라 Executor나 CompletableFuture 유닛과 구별된다.
