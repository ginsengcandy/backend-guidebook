# 락, 뮤텍스, 세마포어

## 학습 목표

- lock, mutex, monitor, semaphore의 목적과 차이를 설명할 수 있다.
- mutual exclusion, permit, critical section, deadlock, starvation을 구분할 수 있다.
- Java `synchronized`, `ReentrantLock`, `Semaphore`를 백엔드 자원 보호와 동시 처리 제한에 연결할 수 있다.

## 핵심 개념

락은 여러 실행 흐름이 공유 자원에 동시에 접근하지 못하도록 순서를 조정하는 동기화 도구다. critical section은 동시에 실행되면 안 되는 코드 영역이다. mutual exclusion은 한 시점에 하나의 스레드만 critical section에 들어가게 하는 성질이다.

뮤텍스(mutex)는 mutual exclusion을 제공하는 대표적인 lock이다. 한 스레드가 mutex를 획득하면 다른 스레드는 같은 mutex가 풀릴 때까지 기다린다. Java의 `synchronized`는 객체 monitor를 이용해 임계 구역을 보호한다.

세마포어(semaphore)는 permit 개수를 가진 동기화 도구다. permit이 1개이면 mutex처럼 동작할 수 있고, permit이 N개이면 동시에 N개 작업만 통과시킬 수 있다. Java `Semaphore` 문서는 permit을 acquire/release하는 방식으로 접근 수를 제한하는 클래스를 제공한다.

`ReentrantLock`은 명시적으로 `lock()`과 `unlock()`을 호출하는 lock이다. 같은 스레드가 이미 잡은 lock을 다시 획득할 수 있는 reentrant 특성이 있으며, tryLock, interruptible lock acquisition, fairness 옵션 같은 기능을 제공한다. Oracle Java 문서의 ReentrantLock/Semaphore API 설명을 임계 구역 보호와 동시성 제한 예시에 반영했다.

## 동작 원리

`synchronized` 블록에 들어가려면 해당 객체의 monitor를 획득해야 한다. 이미 다른 스레드가 monitor를 가지고 있으면 대기한다. synchronized 블록을 빠져나오면 monitor가 release되고, 대기 중인 스레드 중 하나가 다시 획득을 시도한다.

`ReentrantLock`은 `lock.lock()` 후 반드시 `finally`에서 `unlock()`해야 한다. 예외가 발생했는데 unlock하지 않으면 lock이 영원히 풀리지 않아 다른 스레드가 멈춘다. `tryLock()`은 lock을 못 얻을 때 무한 대기하지 않고 다른 경로를 선택하게 해준다.

`Semaphore`는 공유 자원 수를 모델링한다. 예를 들어 외부 API가 동시에 10개 요청까지만 허용한다면 permit 10개짜리 semaphore를 두고 요청 전에 acquire, 종료 후 release한다. 이것은 "한 번에 하나"가 아니라 "한 번에 N개"를 제한한다는 점에서 mutex와 다르다.

deadlock은 서로가 가진 lock을 기다리며 아무도 진행하지 못하는 상태다. A 스레드가 lock1을 잡고 lock2를 기다리고, B 스레드가 lock2를 잡고 lock1을 기다리면 순환 대기가 생긴다. starvation은 어떤 스레드가 계속 기회를 얻지 못하는 상태다. fairness 설정은 starvation 완화에 도움이 될 수 있지만 처리량 비용이 생길 수 있다.

## 백엔드 실무 연결

메모리 안의 공유 cache를 갱신할 때 lock이 필요할 수 있다. 하지만 lock 범위 안에서 DB 호출이나 외부 HTTP 호출을 하면 대기 시간이 길어져 전체 요청이 줄을 선다. critical section은 가능한 짧고 예측 가능해야 한다.

DB connection pool은 semaphore와 비슷하게 볼 수 있다. connection이 20개뿐이면 동시에 DB를 사용하는 작업도 사실상 20개로 제한된다. pool이 꽉 차면 나머지 요청은 permit을 기다리는 것처럼 대기한다.

분산 환경에서는 JVM lock과 DB lock을 구분해야 한다. `synchronized`는 같은 JVM 안에서만 통한다. 여러 파드가 같은 주문을 수정한다면 DB row lock, optimistic lock, distributed lock, unique constraint 같은 외부 동기화가 필요하다.

## 예시

```java
import java.util.concurrent.Semaphore;

class ExternalApiLimiter {
    private final Semaphore permits = new Semaphore(10);

    String call(ApiRequest request) throws InterruptedException {
        permits.acquire();
        try {
            return doHttpCall(request);
        } finally {
            permits.release();
        }
    }

    private String doHttpCall(ApiRequest request) {
        return "ok";
    }
}
```

이 코드는 외부 API 호출 동시성을 10개로 제한한다. `finally`에서 release하지 않으면 예외 발생 후 permit leak이 생겨 시간이 지날수록 모든 요청이 대기할 수 있다.

## 흔한 실수

- lock을 잡은 채 외부 API나 DB를 호출해 임계 구역을 길게 만든다.
- `ReentrantLock.unlock()`을 `finally`에 두지 않아 lock leak을 만든다.
- semaphore permit을 예외 경로에서 반환하지 않는다.
- lock 획득 순서를 통일하지 않아 deadlock을 만든다.
- JVM lock을 분산 lock처럼 사용한다.

## 체크 질문

1. mutex와 semaphore의 가장 중요한 차이는 무엇인가?
2. critical section을 짧게 유지해야 하는 이유는 무엇인가?
3. deadlock이 발생하려면 어떤 식의 순환 대기가 만들어지는가?
4. DB connection pool을 semaphore 관점으로 설명하면 어떤 장점이 있는가?

## 요약

락과 뮤텍스는 공유 자원의 임계 구역을 한 번에 하나의 실행 흐름만 통과하게 한다. 세마포어는 permit 수로 동시 접근 개수를 제한한다. 백엔드에서는 cache 갱신, 외부 API 동시 호출 제한, DB connection pool, 분산 자원 수정에서 락의 범위와 대기 비용, deadlock 가능성을 함께 설계해야 한다.

## 참고 출처

- [Oracle Java 21 ReentrantLock](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/locks/ReentrantLock.html): reentrant lock, 명시적 lock/unlock, tryLock 기능을 반영했다.
- [Oracle Java 21 Semaphore](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/Semaphore.html): permit 기반 acquire/release 모델을 세마포어 설명과 예시에 반영했다.
- [Java concurrency - Wikipedia](https://en.wikipedia.org/wiki/Java_concurrency): synchronized block이 mutual exclusion과 visibility를 제공한다는 내용을 lock 설명에 반영했다.

## 자체 검수

이 유닛은 mutex, monitor, permit, critical section, ReentrantLock, Semaphore, deadlock, starvation처럼 락 계열 동기화 도구 전용 용어로 구성했다. 예시도 semaphore로 외부 API 동시 호출 수를 제한하므로 일반 동시성 문제 문서와 구별된다.
