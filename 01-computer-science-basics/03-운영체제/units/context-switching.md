# 컨텍스트 스위칭

## 학습 목표

- 컨텍스트 스위칭이 CPU 실행 주체를 바꾸기 위해 어떤 상태를 저장/복원하는지 설명할 수 있다.
- running, ready, blocked 상태와 scheduler, time slice, interrupt의 관계를 이해한다.
- 백엔드에서 thread pool 과다 생성, blocking I/O, lock 대기가 컨텍스트 스위칭 비용으로 이어지는 상황을 설명할 수 있다.

## 핵심 개념

컨텍스트 스위칭은 CPU가 실행하던 프로세스나 스레드를 잠시 멈추고 다른 실행 단위로 넘어가는 과정이다. 운영체제는 현재 실행 단위의 program counter, stack pointer, CPU register, scheduling state, memory mapping 관련 정보를 저장하고, 다음 실행 단위의 상태를 복원한다.

스케줄러는 ready queue에 있는 실행 가능한 task 중 다음에 CPU를 받을 대상을 고른다. 현재 task가 time slice를 다 쓰거나, I/O를 기다리며 blocked 상태가 되거나, 더 높은 우선순위 task가 깨면 스케줄링 결정이 일어난다.

상태 전이는 중요하다. running은 CPU를 실제로 쓰는 상태, ready는 CPU만 받으면 실행 가능한 상태, blocked는 socket read, disk I/O, lock, sleep 같은 조건을 기다리는 상태다. blocked task는 CPU를 쓰지 않지만, 깨어나면 다시 ready queue에 들어간다.

Linux scheduler와 일반 운영체제 교재는 CPU register와 커널 관리 상태를 저장/복원하는 비용을 컨텍스트 스위칭의 핵심으로 설명한다. 이 유닛은 그 원리를 서버 관점의 "스레드가 많다고 처리량이 무조건 늘지 않는다"는 설명에 반영했다.

## 동작 원리

컨텍스트 스위칭은 단순한 함수 호출보다 무겁다. 사용자 모드에서 커널 모드로 들어가 스케줄러가 개입하고, 실행 문맥 저장/복원, CPU cache locality 손실, TLB 영향, run queue 관리 비용이 발생할 수 있다.

스레드 간 스위칭은 같은 프로세스 주소 공간을 공유하므로 프로세스 간 스위칭보다 가벼울 수 있다. 하지만 가볍다는 말은 무료라는 뜻이 아니다. 수천 개의 runnable thread가 CPU 코어 수보다 훨씬 많으면 스케줄러는 계속 실행 대상을 바꾸고, 실제 비즈니스 로직보다 스위칭에 시간을 더 쓸 수 있다.

blocking I/O가 많은 서버에서는 스레드가 자주 blocked 상태가 된다. 전통적인 thread-per-request 모델은 blocked 중인 요청을 유지하기 위해 많은 스레드가 필요할 수 있다. 반대로 event loop나 virtual thread는 blocking을 다루는 방식이 다르지만, carrier thread, pinning, blocking call의 성격을 이해해야 한다.

lock 대기도 컨텍스트 스위칭을 만든다. 어떤 스레드가 mutex를 얻지 못하면 blocked 또는 parking 상태가 되고, lock이 풀릴 때 다시 깨워져 ready 상태로 이동한다. 이 과정이 잦으면 CPU 사용률이 낮아도 latency가 커질 수 있다.

## 백엔드 실무 연결

thread pool 크기를 CPU 코어 수와 작업 성격에 맞추지 않으면 컨텍스트 스위칭이 늘어난다. CPU-bound 작업은 코어 수보다 훨씬 많은 스레드를 둔다고 빨라지지 않는다. I/O-bound 작업은 대기 시간이 있으므로 더 많은 스레드가 필요할 수 있지만, 무제한 증가는 memory와 scheduler 비용을 만든다.

Java 서버에서 thread dump에 `WAITING`, `TIMED_WAITING`, `BLOCKED`가 많다면 CPU 계산보다 lock, condition, sleep, I/O 대기가 병목일 수 있다. `vmstat`의 context switch 수, `pidstat -w`, `perf sched` 같은 도구는 OS 수준 전환 빈도를 보는 데 도움이 된다.

API latency가 높은데 CPU 사용률이 낮다면 "스레드가 놀고 있다"가 아니라 "대기 상태에서 깨고 잠드는 비용이 크다"일 수 있다. DB connection pool 대기, synchronized 블록 경합, 외부 API timeout이 모두 스케줄링 상태 전이를 만든다.

## 예시

```bash
# 초당 컨텍스트 스위칭과 run queue 관찰
vmstat 1

# 프로세스별 voluntary/non-voluntary context switch 관찰
pidstat -w -p <pid> 1

# Java 스레드 상태 확인
jstack <pid> | grep -E 'java.lang.Thread.State|BLOCKED|WAITING|RUNNABLE'
```

voluntary context switch는 스레드가 I/O, sleep, lock 대기처럼 스스로 CPU를 놓는 경우가 많다. non-voluntary context switch는 time slice 만료나 선점 때문에 CPU를 빼앗기는 경우를 의심할 수 있다.

## 흔한 실수

- 스레드 수를 늘리면 처리량이 무조건 증가한다고 생각한다.
- CPU 사용률만 보고 컨텍스트 스위칭 비용을 놓친다.
- `RUNNABLE`을 항상 CPU 사용 중으로 해석한다. Java에서는 native I/O 대기와 섞여 보일 수 있다.
- lock 경합을 애플리케이션 로직 문제로만 보고 OS 스케줄링 비용을 보지 않는다.
- virtual thread를 쓰면 모든 blocking 비용이 사라진다고 오해한다.

## 체크 질문

1. 컨텍스트 스위칭 때 저장/복원해야 하는 대표 상태는 무엇인가?
2. ready 상태와 blocked 상태는 어떻게 다른가?
3. CPU-bound 작업에서 스레드 수를 과도하게 늘리면 왜 성능이 떨어질 수 있는가?
4. voluntary context switch가 많이 보일 때 어떤 대기 원인을 의심할 수 있는가?

## 요약

컨텍스트 스위칭은 CPU 실행 주체를 바꾸기 위해 register, program counter, stack pointer, scheduling state를 저장하고 복원하는 과정이다. task가 running, ready, blocked 상태를 오가며 스케줄러가 개입한다. 백엔드에서는 thread pool 크기, blocking I/O, lock 경합, DB pool 대기가 컨텍스트 스위칭과 latency로 이어진다.

## 참고 출처

- [Linux kernel - Wikipedia](https://en.wikipedia.org/wiki/Linux_kernel): Linux 커널이 프로세스, 스케줄링, 메모리 같은 OS 자원을 관리한다는 배경을 반영했다.
- [Pthreads - Wikipedia](https://en.wikipedia.org/wiki/Pthreads): thread가 여러 실행 흐름으로 겹쳐 실행되며 mutex/condition variable과 함께 동작한다는 내용을 스레드 상태 설명에 반영했다.
- [Oracle Java 21 Thread](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Thread.html): Java thread 상태와 JVM 스레드 관찰 맥락을 반영했다.

## 자체 검수

이 유닛은 context switch, scheduler, ready queue, running, blocked, time slice, CPU register, program counter처럼 스케줄링 전용 용어를 중심으로 작성했다. 예시도 `vmstat`, `pidstat -w`, thread state 관찰이므로 프로세스/스레드 소개 문서와 구별된다.
