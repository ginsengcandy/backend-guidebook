# ExecutorService

## 학습 목표

- `ExecutorService`가 task 제출과 thread 관리를 분리하는 API임을 설명할 수 있다.
- thread pool size, queue, `Future`, shutdown, rejection policy를 이해한다.
- 백엔드에서 비동기 작업, 외부 호출 병렬화, graceful shutdown에 executor를 안전하게 사용할 수 있다.

## 핵심 개념

`ExecutorService`는 `Runnable`이나 `Callable` task를 제출하고 실행을 관리하는 고수준 API다. 직접 `new Thread()`를 반복하는 대신 thread pool이 thread 생성, 재사용, task queueing을 관리한다.

`submit`은 `Future`를 반환한다. `Future.get()`은 결과가 준비될 때까지 blocking하고, task 안에서 던진 예외는 `ExecutionException`으로 감싸져 전달된다. `execute`는 결과를 반환하지 않고 예외 처리 방식도 다르다.

Thread pool은 worker thread 수, queue 크기, keep-alive, rejection policy로 동작이 결정된다. 무제한 queue와 무제한 thread는 둘 다 위험하다. queue가 무한이면 latency와 memory가 쌓이고, thread가 무한이면 context switching과 stack memory가 터진다.

## 동작 원리

Fixed thread pool은 정해진 수의 worker가 queue에서 task를 꺼내 실행한다. worker가 모두 바쁘면 새 task는 queue에서 기다린다. Cached thread pool은 필요할 때 thread를 늘리고 쉬는 thread를 회수하지만, burst traffic에서 thread가 급증할 수 있다.

Executor는 종료하지 않으면 JVM이 계속 살아 있을 수 있다. `shutdown()`은 새 task를 받지 않고 기존 task를 끝내며, `shutdownNow()`는 대기 task를 반환하고 실행 중 task interrupt를 시도한다. graceful shutdown에는 timeout과 강제 종료 fallback이 필요하다.

Task 안에서 blocking I/O를 수행하면 worker가 그 시간 동안 묶인다. 같은 executor에 CPU 작업과 느린 I/O 작업을 섞으면 I/O 대기가 CPU 작업까지 밀어낼 수 있다. 작업 성격별 executor 분리가 필요할 수 있다.

## 백엔드 실무 연결

외부 API 여러 개를 병렬 호출할 때 executor를 사용할 수 있다. 하지만 downstream의 rate limit과 connection pool 크기를 넘는 병렬성은 오히려 장애를 만든다. thread pool size는 downstream capacity와 timeout 정책까지 함께 정한다.

Spring `@Async`도 내부적으로 executor를 사용한다. 기본 executor 설정을 모르면 운영에서 thread 이름, queue, rejection이 추적되지 않는다. 반드시 명시적인 bean과 metric을 둔다.

애플리케이션 종료 시 executor가 처리 중인 작업을 어떻게 끝낼지 정해야 한다. 결제 후처리, 알림 발송, outbox relay는 중간에 끊겨도 재처리 가능한 구조여야 한다.

## 예시

```java
ExecutorService executor = Executors.newFixedThreadPool(8);
try {
    Future<UserProfile> future = executor.submit(() -> api.fetchProfile(userId));
    UserProfile profile = future.get(2, TimeUnit.SECONDS);
} finally {
    executor.shutdown();
}
```

`get`에 timeout을 두지 않으면 호출 스레드가 무기한 기다릴 수 있다. 운영에서는 executor를 요청마다 만들지 않고 애플리케이션 lifecycle에 맞춰 관리한다.

## 흔한 실수

- 요청마다 executor를 새로 만든다.
  ```java
  ExecutorService ex = Executors.newFixedThreadPool(10); // 요청마다 생성하면 thread leak
  ```
- `Future.get()`에 timeout을 두지 않는다.
  ```java
  future.get(); // downstream 장애 시 무기한 대기 가능
  ```
- 무제한 cached pool로 외부 API를 때린다.
  ```java
  Executors.newCachedThreadPool();
  ```

## 체크 질문

1. ExecutorService는 직접 Thread 생성과 무엇이 다른가?
2. Thread pool queue가 무한이면 어떤 장애가 생길 수 있는가?
3. `shutdown`과 `shutdownNow`는 어떻게 다른가?
4. I/O 작업과 CPU 작업 executor를 분리해야 할 수 있는 이유는 무엇인가?

## 요약

ExecutorService는 task 제출과 thread pool 관리를 분리한다. pool size, queue, timeout, rejection, shutdown 정책이 실제 안정성을 결정한다. 백엔드에서는 외부 호출 병렬화와 비동기 작업에 유용하지만, downstream capacity와 graceful shutdown을 함께 설계해야 한다.

## 참고 출처

- [Oracle Java 21 ExecutorService](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ExecutorService.html): task 제출, shutdown, Future 반환 계약을 반영했다.
- [Oracle Java 21 Executors](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/Executors.html): fixed/cached thread pool factory 설명을 반영했다.
- [Oracle Java 21 Future](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/Future.html): `get`, timeout, cancellation 동작을 반영했다.

## 자체 검수

이 유닛은 ExecutorService, thread pool, queue, Future, shutdown, rejection, worker thread처럼 executor 전용 개념으로 구성했다. 흔한 실수도 요청별 executor 생성과 timeout 없는 Future라 동시성 일반론과 다르다.
