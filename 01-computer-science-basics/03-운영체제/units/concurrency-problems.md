# 동시성 문제

## 학습 목표

- race condition, atomicity, visibility, ordering, critical section을 구분할 수 있다.
- Java Memory Model의 happens-before가 공유 데이터 관찰에 왜 필요한지 이해한다.
- 백엔드 요청 동시 처리에서 lost update, 중복 처리, stale read를 예방할 수 있다.

## 핵심 개념

동시성 문제는 여러 실행 흐름이 같은 자원에 접근할 때 결과가 실행 순서에 따라 달라지는 문제다. 스레드, 프로세스, DB transaction, 분산 서버 인스턴스 모두 동시성 문제를 만들 수 있다.

race condition은 두 작업의 상대적 타이밍이 결과를 바꾸는 상황이다. 예를 들어 두 요청이 동시에 같은 재고 값을 읽고 각각 1씩 감소시켜 저장하면, 실제로는 2개가 팔렸는데 DB에는 1개만 감소할 수 있다. 이것이 lost update다.

atomicity는 작업이 중간 상태 없이 한 번에 일어난 것처럼 보여야 한다는 성질이다. `count++`는 한 줄이지만 읽기, 더하기, 쓰기의 여러 단계로 나뉜다. 여러 스레드가 동시에 실행하면 중간 단계가 섞일 수 있다.

visibility는 한 스레드의 쓰기가 다른 스레드에게 언제 보이는가의 문제다. ordering은 컴파일러, CPU, 런타임 최적화로 읽기/쓰기 순서가 관찰상 달라질 수 있는 문제다. Java Memory Model은 happens-before 관계를 통해 어떤 쓰기가 어떤 읽기에 보장되어 보이는지 정의한다. Java concurrency와 Java memory model 자료의 "스레드가 공유 메모리를 통해 상호작용하고, 동기화가 가시성과 순서 보장을 제공한다"는 설명을 반영했다.

## 동작 원리

동시성 버그는 보통 세 조건이 함께 있을 때 생긴다. 공유 mutable state가 있고, 둘 이상의 실행 흐름이 접근하며, 그중 하나 이상이 쓰기 작업을 한다. 읽기만 여러 번 하는 immutable 객체는 위험이 훨씬 작다.

`if (!processed.contains(id)) { processed.add(id); process(); }`는 원자적이지 않다. 두 스레드가 동시에 `contains`를 false로 보고 둘 다 처리할 수 있다. 이 문제는 synchronized, lock, atomic operation, DB unique constraint, idempotency key 저장 같은 방식으로 "확인과 기록"을 하나의 원자적 단계로 묶어야 한다.

visibility 문제는 더 조용히 나타난다. 한 스레드가 `shutdown = true`를 써도 다른 스레드가 계속 false를 읽을 수 있다. `volatile`, lock, thread-safe collection, concurrent primitive는 happens-before 관계를 만들어 최신 쓰기가 보이도록 돕는다.

ordering 문제는 double-checked locking 같은 패턴에서 드러난다. 객체 참조가 먼저 보이고 내부 필드 초기화가 나중에 보이는 식의 재정렬 가능성을 막으려면 `volatile`이나 안전한 초기화 패턴이 필요하다.

## 백엔드 실무 연결

웹 서버는 같은 endpoint를 여러 요청 스레드가 동시에 실행한다. controller나 service가 singleton bean이면 필드에 요청별 상태를 저장하는 순간 여러 요청이 그 필드를 공유한다. 요청별 데이터는 지역 변수, request scope, method parameter로 유지해야 한다.

재고 차감, 쿠폰 사용, 포인트 적립은 DB transaction과 lock 전략이 필요하다. 애플리케이션 메모리의 synchronized만으로는 여러 서버 인스턴스 사이의 동시성을 막지 못한다. DB row lock, optimistic locking version column, unique constraint, Redis atomic command 같은 외부 일관성 장치가 필요할 수 있다.

idempotency도 동시성 문제다. 같은 결제 요청이 timeout 후 재시도될 때 두 서버가 동시에 처리하면 중복 결제가 발생한다. idempotency key를 unique index로 저장하고, 삽입 성공한 요청만 실제 결제를 수행하는 구조가 안전하다.

## 예시

```java
import java.util.Set;
import java.util.concurrent.ConcurrentHashMap;

class IdempotencyGuard {
    private final Set<String> processingKeys = ConcurrentHashMap.newKeySet();

    boolean tryStart(String key) {
        return processingKeys.add(key);
    }

    void finish(String key) {
        processingKeys.remove(key);
    }
}
```

`ConcurrentHashMap.newKeySet().add()`는 확인과 추가를 원자적으로 수행한다. 단, 이 코드는 단일 JVM 안에서만 안전하므로 여러 서버 인스턴스가 있으면 DB unique key나 Redis `SET NX` 같은 외부 원자 연산이 필요하다.

## 흔한 실수

- `count++` 같은 단일 코드 줄을 atomic operation으로 착각한다.
- singleton bean 필드에 요청별 값을 저장한다.
- Java lock으로 여러 서버 인스턴스 사이의 중복 처리를 막으려 한다.
- visibility 문제를 재현이 어렵다는 이유로 무시한다.
- `ConcurrentHashMap`을 써도 여러 연산을 묶은 check-then-act는 자동으로 안전하다고 착각한다.

## 체크 질문

1. race condition과 lost update는 어떤 관계인가?
2. atomicity와 visibility는 서로 다른 문제인데, 각각 무엇을 보장하는가?
3. 단일 JVM lock이 분산 서버 환경에서 부족한 이유는 무엇인가?
4. idempotency key를 unique index로 저장하면 어떤 동시성 문제를 줄일 수 있는가?

## 요약

동시성 문제는 공유 mutable state에 여러 실행 흐름이 접근할 때 발생한다. race condition, atomicity 부족, visibility 부족, ordering 문제는 서로 다른 층위의 버그를 만든다. 백엔드에서는 thread-safe collection, lock, atomic primitive뿐 아니라 DB transaction, unique constraint, optimistic locking, Redis atomic command까지 함께 고려해야 한다.

## 참고 출처

- [Java memory model - Wikipedia](https://en.wikipedia.org/wiki/Java_memory_model): Java에서 threads가 memory를 통해 상호작용하고 happens-before가 가시성과 순서를 정의한다는 설명을 반영했다.
- [Java concurrency - Wikipedia](https://en.wikipedia.org/wiki/Java_concurrency): 동기화가 mutual exclusion뿐 아니라 visibility를 제공한다는 내용을 반영했다.
- [Oracle Java 21 ConcurrentHashMap](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html): concurrent collection을 이용한 원자적 set 추가 예시에 반영했다.

## 자체 검수

이 유닛은 race condition, atomicity, visibility, ordering, happens-before, lost update, idempotency key처럼 동시성 버그 전용 용어와 사례로 구성했다. 예시도 JVM 내부 원자 set과 분산 idempotency 한계를 함께 다루므로 락 API 설명이나 컨텍스트 스위칭 문서로 그대로 옮길 수 없다.
