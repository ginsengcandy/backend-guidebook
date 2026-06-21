# Virtual Thread 개념

## 학습 목표

- Virtual Thread가 JVM이 관리하는 lightweight thread라는 점을 설명할 수 있다.
- platform thread, carrier thread, blocking, pinning, thread-per-request 모델을 구분할 수 있다.
- 백엔드에서 I/O-bound 요청 처리에 Virtual Thread를 적용할 때의 장점과 한계를 이해한다.

## 핵심 개념

Virtual Thread는 Java 21에서 정식 도입된 경량 스레드다. 기존 platform thread는 OS thread와 밀접하게 연결되지만, virtual thread는 JVM이 scheduling하며 필요한 순간 platform thread인 carrier thread에 mount되어 실행된다.

OpenJDK JEP 444는 virtual thread의 목표를 "thread-per-request style" 서버 애플리케이션의 확장성을 높이는 것으로 설명한다. 즉 callback/reactive 스타일로 바꾸지 않고도 blocking처럼 보이는 코드를 많은 동시 요청에 사용할 수 있게 하려는 기능이다.

Virtual Thread는 I/O 대기 중 carrier thread를 점유하지 않도록 unmount될 수 있다. 그래서 blocking I/O가 많은 작업에서 platform thread 수보다 훨씬 많은 동시 작업을 표현할 수 있다. 하지만 CPU-bound 작업을 더 빠르게 만드는 마법은 아니다.

Pinning은 virtual thread가 carrier thread에서 내려오지 못하고 붙잡는 상황이다. synchronized block 안에서 blocking하거나 native/foreign call이 관여하면 pinning이 문제가 될 수 있다. 이 경우 carrier thread가 묶여 scalability가 떨어질 수 있다.

## 동작 원리

Virtual thread는 생성 비용과 대기 비용이 낮아 task마다 하나씩 만드는 방식이 가능하다. `Executors.newVirtualThreadPerTaskExecutor()`는 제출된 task마다 virtual thread를 생성해 실행한다.

Virtual thread가 blocking operation을 만나면 JVM은 가능한 경우 continuation을 저장하고 carrier thread를 다른 virtual thread 실행에 돌려준다. I/O가 준비되면 virtual thread를 다시 carrier에 mount해 이어서 실행한다.

ThreadLocal은 virtual thread에서도 사용할 수 있지만, virtual thread 수가 매우 많아질 수 있어 무거운 ThreadLocal 사용은 비용이 커진다. request context 전파와 cleanup 정책을 더 신중하게 봐야 한다.

## 백엔드 실무 연결

전통적인 servlet request handler가 대부분 DB/HTTP I/O 대기라면 virtual thread가 thread pool 고갈을 줄이는 데 도움이 될 수 있다. 요청마다 platform thread 하나를 오래 붙잡는 대신 virtual thread가 대기를 표현한다.

Connection pool 크기는 그대로 병목이다. virtual thread를 10만 개 만들 수 있어도 DB connection이 30개면 동시에 DB query를 실행할 수 있는 수는 30개다. virtual thread 도입은 pool sizing, timeout, backpressure를 없애지 않는다.

CPU-bound 작업, 대형 JSON serialization, 암호화, 압축은 carrier CPU를 실제로 사용한다. 이런 작업은 virtual thread 수를 늘린다고 빨라지지 않고 CPU core 수와 알고리즘 효율이 중요하다.

## 예시

```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    Future<String> profile = executor.submit(() -> userClient.fetchProfile(userId));
    Future<String> points = executor.submit(() -> pointClient.fetchPoints(userId));

    return new UserPage(profile.get(), points.get());
}
```

I/O-bound 외부 호출을 동기 코드처럼 작성하면서 많은 동시 작업을 표현할 수 있다. 다만 각 client의 timeout과 connection pool 제한은 별도로 설정해야 한다.

## 흔한 실수

- Virtual Thread가 CPU 작업을 자동으로 빠르게 만든다고 생각한다.
  ```java
  executor.submit(() -> heavyHashing(bytes)); // CPU-bound는 core 수가 병목
  ```
- DB connection pool 제한을 잊는다.
  ```yaml
  virtualThreads: 10000
  datasource.maximumPoolSize: 20
  ```
- synchronized 안에서 blocking 호출을 수행한다.
  ```java
  synchronized (lock) {
      httpClient.send(request, handler); // pinning 위험
  }
  ```

## 체크 질문

1. Virtual Thread와 platform thread는 OS thread 사용 관점에서 어떻게 다른가?
2. Virtual Thread가 I/O-bound 서버에 유리한 이유는 무엇인가?
3. Pinning은 어떤 상황에서 scalability를 떨어뜨릴 수 있는가?
4. Virtual Thread를 써도 connection pool과 timeout이 필요한 이유는 무엇인가?

## 요약

Virtual Thread는 JVM이 관리하는 경량 thread로, thread-per-request 스타일을 더 큰 동시성으로 확장하기 위한 기능이다. I/O 대기 중 carrier thread를 비울 수 있어 blocking 코드의 확장성을 높인다. 하지만 CPU-bound 작업, pool 제한, timeout, pinning, ThreadLocal 비용은 여전히 설계해야 한다.

## 참고 출처

- [JEP 444 - Virtual Threads](https://openjdk.org/jeps/444): Java 21 virtual thread의 목표, thread-per-request 모델, scheduling 개념을 반영했다.
- [Oracle Java 21 Thread](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Thread.html): platform/virtual thread API와 thread builder 설명을 반영했다.
- [Oracle Java 21 Executors](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/Executors.html): `newVirtualThreadPerTaskExecutor` 사용 예시를 반영했다.

## 자체 검수

이 유닛은 virtual thread, platform thread, carrier thread, mount/unmount, pinning, thread-per-request, newVirtualThreadPerTaskExecutor처럼 Virtual Thread 전용 개념으로 구성했다. 흔한 실수도 CPU-bound 오해, DB pool 병목, synchronized pinning이라 일반 Executor 유닛과 구별된다.
