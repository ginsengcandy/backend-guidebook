# 프로세스와 스레드

## 학습 목표

- 프로세스와 스레드의 실행 단위, 자원 소유, 메모리 공유 범위를 구분할 수 있다.
- PID, address space, PCB, TCB, heap, stack, file descriptor를 서버 실행 구조와 연결할 수 있다.
- JVM 기반 백엔드에서 프로세스 하나와 여러 요청 처리 스레드가 어떻게 함께 동작하는지 설명할 수 있다.

## 핵심 개념

프로세스는 실행 중인 프로그램의 운영체제 단위다. 운영체제는 프로세스마다 PID를 부여하고, 독립적인 가상 주소 공간, 열린 file descriptor 목록, signal 처리 상태, 권한, 현재 작업 디렉터리 같은 실행 문맥을 관리한다. 같은 실행 파일에서 시작했더라도 두 프로세스는 기본적으로 서로의 메모리를 직접 읽고 쓰지 못한다.

스레드는 프로세스 안에서 실행되는 더 작은 실행 흐름이다. 같은 프로세스의 스레드들은 code 영역, heap, static/global data, 열린 file descriptor를 공유하지만 각자 call stack과 register 문맥을 가진다. 이 차이 때문에 스레드는 데이터 공유가 쉽지만 race condition도 쉽게 만든다.

운영체제는 프로세스 정보를 PCB(Process Control Block) 같은 내부 구조에 저장하고, 스레드별 실행 상태는 TCB(Thread Control Block)나 커널 task 구조로 추적한다. Linux에서는 구현 세부상 프로세스와 스레드를 모두 task로 다루며, 스레드는 주소 공간 같은 자원을 공유하는 task로 볼 수 있다.

POSIX Threads는 하나의 프로그램 안에서 여러 흐름의 작업을 제어하는 API 모델을 제공한다. pthread 문서와 POSIX 계열 설명은 thread creation, join, mutex, condition variable 같은 기능을 다루며, 이 유닛은 이를 "스레드는 같은 프로세스 안에서 겹쳐 실행되는 작업 흐름"이라는 설명에 반영했다.

## 동작 원리

프로그램을 실행하면 운영체제는 실행 파일을 읽고 code/text, data, heap, stack을 포함하는 주소 공간을 만든다. `main`이 시작되면 초기 스레드가 생기고, 이 스레드가 추가 스레드를 만들 수 있다. JVM 서버라면 `java` 프로세스 하나가 뜨고, 그 안에서 GC 스레드, JIT 컴파일러 스레드, HTTP worker thread, scheduler thread 등이 함께 존재한다.

프로세스 간 통신은 별도 통로가 필요하다. pipe, socket, shared memory, message queue, file, signal 같은 IPC를 사용한다. 반대로 같은 프로세스의 스레드는 heap 객체를 바로 공유한다. 그래서 `static Map`이나 singleton bean 상태를 여러 요청 스레드가 동시에 만질 수 있다.

스레드가 공유하는 것은 편리하지만 위험하다. 한 요청 스레드가 `ArrayList`에 원소를 추가하는 중 다른 스레드가 같은 리스트를 순회하면 구조가 깨지거나 예외가 발생할 수 있다. 각 스레드의 stack에 있는 지역 변수는 독립적이지만, 지역 변수가 참조하는 객체가 heap에 있고 공유된다면 그 객체는 동시성 문제가 된다.

file descriptor도 프로세스 자원이다. Unix 계열에서 FD는 파일, socket, pipe 같은 I/O 자원에 대한 정수 핸들이다. 같은 프로세스의 여러 스레드가 같은 socket FD를 공유할 수 있으므로, 네트워크 서버는 이 FD를 어떤 스레드가 읽고 쓸지 명확히 제어해야 한다.

## 백엔드 실무 연결

Spring Boot 애플리케이션은 보통 하나의 JVM 프로세스로 배포된다. 이 프로세스 안에서 Tomcat/Netty worker thread가 동시에 요청을 처리한다. "요청마다 프로세스가 새로 뜬다"가 아니라 "하나의 프로세스 안 여러 스레드가 요청을 나눠 처리한다"에 가깝다.

Kubernetes에서 `ps`, `top`, `jcmd`, `jstack`, `/proc/<pid>/status`를 보면 JVM 프로세스와 스레드를 관찰할 수 있다. CPU가 높을 때는 어떤 프로세스가 높은지 먼저 보고, 그 안에서 어떤 스레드가 바쁜지 thread dump로 좁힌다.

프로세스 격리는 장애 전파를 줄인다. 한 JVM 프로세스가 OOM으로 죽어도 다른 파드나 프로세스는 직접 메모리를 공유하지 않으므로 즉시 같이 죽지는 않는다. 반면 같은 프로세스 안 스레드들은 heap을 공유하므로 memory leak이나 deadlock의 영향을 함께 받는다.

## 예시

```bash
# 현재 JVM 프로세스 확인
jps -l

# 특정 프로세스의 스레드 수, 열린 FD 수 관찰
cat /proc/<pid>/status | grep -E 'Threads|VmRSS|VmSize'
ls /proc/<pid>/fd | wc -l

# Java 스레드 덤프
jstack <pid> > thread-dump.txt
```

`Threads`가 비정상적으로 늘면 thread leak이나 잘못된 executor 생성이 의심된다. FD 수가 계속 증가하면 파일, socket, HTTP connection을 닫지 않는 leak을 확인해야 한다.

## 흔한 실수

- 프로세스 메모리와 스레드 stack을 같은 것으로 생각한다.
- 지역 변수는 항상 안전하다고 단정한다. 지역 변수가 공유 객체를 참조하면 안전하지 않다.
- 요청별로 `new Thread()`를 만들어 스레드 수를 통제하지 못한다.
- FD leak을 heap leak으로 오해한다. socket/file descriptor 고갈은 메모리와 다른 자원 고갈이다.
- 멀티프로세스 배포와 멀티스레드 실행의 격리 수준을 혼동한다.

## 체크 질문

1. 같은 프로세스의 스레드들이 공유하는 자원과 공유하지 않는 자원은 무엇인가?
2. JVM 서버에서 요청 처리 스레드가 singleton bean의 필드를 동시에 수정하면 어떤 문제가 생길 수 있는가?
3. 프로세스 간 통신에 IPC가 필요한 이유는 무엇인가?
4. FD 수 증가와 thread 수 증가는 각각 어떤 장애 신호일 수 있는가?

## 요약

프로세스는 운영체제가 자원을 소유하고 격리하는 실행 단위이고, 스레드는 같은 프로세스 안에서 CPU 실행 흐름을 나누는 단위다. 스레드는 heap과 FD를 공유하고 stack과 register 문맥은 별도로 가진다. 백엔드 서버는 보통 JVM 프로세스 하나 안에서 여러 worker thread가 요청을 처리하므로, 공유 객체와 스레드 수, FD 수를 운영 관점에서 함께 봐야 한다.

## 참고 출처

- [Pthreads - Wikipedia](https://en.wikipedia.org/wiki/Pthreads): POSIX thread가 한 프로그램 안의 여러 실행 흐름을 만들고 제어하는 모델이라는 설명을 스레드 개념에 반영했다.
- [File descriptor - Wikipedia](https://en.wikipedia.org/wiki/File_descriptor): Unix 계열에서 FD가 프로세스 고유의 I/O 자원 핸들이며 socket, pipe, file을 가리킬 수 있다는 내용을 반영했다.
- [Oracle Java 21 Thread](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Thread.html): Java 스레드가 JVM 안의 실행 흐름으로 다뤄지는 점을 JVM 서버 설명에 반영했다.

## 자체 검수

이 유닛은 PID, address space, PCB, TCB, heap 공유, stack 분리, file descriptor, JVM worker thread처럼 프로세스와 스레드 전용 개념으로 구성했다. 예시도 `/proc/<pid>`, `jstack`, FD 수 관찰이라 메모리나 파일 시스템 단독 문서에 그대로 붙이면 초점이 달라진다.
