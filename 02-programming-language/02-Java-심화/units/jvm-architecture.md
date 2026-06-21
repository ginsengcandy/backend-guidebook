# JVM 구조

## 학습 목표

- JVM이 class file을 실행하기 위해 class loader, runtime data area, execution engine, native interface를 어떻게 사용하는지 설명할 수 있다.
- JIT compiler, interpreter, bytecode, HotSpot 같은 용어를 구분할 수 있다.
- 백엔드 서버에서 JVM 옵션, thread dump, heap dump, GC log가 어느 JVM 구성 요소와 연결되는지 이해한다.

## 핵심 개념

JVM(Java Virtual Machine)은 Java bytecode를 실행하는 추상 머신이다. Java 소스 코드는 `javac`로 `.class` 파일의 bytecode가 되고, JVM은 이 bytecode를 로드하고 검증하고 실행한다. JVM 덕분에 같은 class file이 운영체제와 CPU가 다른 환경에서도 JVM 구현만 있으면 실행될 수 있다.

JVM은 크게 class loading subsystem, runtime data area, execution engine, native interface로 나눠 설명할 수 있다. Class loader는 class file을 찾아 로드하고, runtime data area는 heap, stack, method area 같은 실행 중 메모리 영역을 제공한다. Execution engine은 bytecode를 interpreter로 실행하거나 JIT compiler로 native code로 컴파일한다.

HotSpot JVM은 자주 실행되는 코드를 찾아 최적화하는 JIT 컴파일러를 사용한다. 처음에는 interpreter로 실행하다가 충분히 "뜨거운" 코드가 되면 profiling 정보를 바탕으로 컴파일한다. 그래서 Java 서버는 시작 직후와 warm-up 이후 성능이 달라질 수 있다.

## 동작 원리

애플리케이션이 시작되면 JVM은 main class를 로드하고 검증한 뒤 `main` method를 실행한다. 실행 중 필요한 class는 lazy하게 로드될 수 있다. bytecode verifier는 type safety와 stack 사용이 JVM 규칙을 위반하지 않는지 확인한다.

각 Java thread는 JVM stack을 가지고 method 호출마다 stack frame을 쌓는다. 객체는 heap에 생성되고 GC가 수명을 관리한다. method metadata와 runtime constant pool은 method area 계열 메모리에 보관된다.

Execution engine은 bytecode 명령을 하나씩 해석하거나 native code로 컴파일한다. JIT 최적화는 method inlining, escape analysis, lock elision 같은 기법을 사용할 수 있지만, 최적화는 JVM 구현과 런타임 profile에 따라 달라진다. 따라서 microbenchmark 없이 "이 코드가 항상 빠르다"고 단정하면 위험하다.

Native interface는 JNI 같은 경로로 C/C++ native library를 호출할 수 있게 한다. native call은 Java heap 밖 메모리와 OS 자원을 사용할 수 있으므로 heap dump에는 안 보이는 문제가 생길 수 있다.

## 백엔드 실무 연결

Spring Boot 서버를 운영할 때 보는 `jstack`, `jmap`, `jcmd`, GC log는 JVM 내부 영역을 관찰하는 도구다. thread dump는 JVM stack과 thread state를, heap dump는 heap 객체 그래프를, GC log는 garbage collector의 동작과 pause를 보여준다.

Warm-up은 성능 테스트에서 중요하다. JIT가 충분히 최적화되기 전 throughput과 latency를 측정하면 운영 중 안정 상태를 대표하지 못한다. 반대로 serverless나 짧게 뜨는 batch는 warm-up 시간이 실제 사용자 지연에 포함된다.

Native memory를 쓰는 라이브러리, direct buffer, compression, TLS 구현은 JVM heap 밖도 사용할 수 있다. 컨테이너 memory limit을 잡을 때 `-Xmx`만 보면 부족하고 metaspace, code cache, thread stack, native allocation 여유를 남겨야 한다.

## 예시

```bash
java -XX:+PrintCompilation -jar app.jar
jcmd <pid> VM.command_line
jcmd <pid> VM.version
jstack <pid> > thread-dump.txt
```

`PrintCompilation`은 JIT compilation 활동을 보여준다. 운영에서 상시 켜기보다는 성능 분석 환경에서 warm-up과 hot method를 이해하는 데 사용한다.

## 흔한 실수

- JVM heap만 JVM 메모리라고 생각한다.
  ```bash
  java -Xmx512m -jar app.jar
  # metaspace, thread stack, direct memory 공간도 필요하다.
  ```
- 시작 직후 벤치마크 결과를 안정 성능으로 해석한다.
  ```java
  // main에서 한 번 실행한 시간만 보고 API 성능을 단정하면 JIT warm-up을 놓친다.
  ```
- native library 메모리 누수를 heap dump로만 찾는다.
  ```bash
  jcmd <pid> VM.native_memory summary
  ```

## 체크 질문

1. JVM에서 class loader와 execution engine은 각각 어떤 역할을 하는가?
2. Interpreter 실행과 JIT compiled code 실행은 어떤 차이가 있는가?
3. Heap dump와 thread dump는 각각 JVM의 어떤 영역을 보는가?
4. 컨테이너 메모리 제한에서 `-Xmx` 외에 고려해야 할 영역은 무엇인가?

## 요약

JVM은 bytecode를 로드, 검증, 실행하는 런타임이다. class loader, runtime data area, execution engine, native interface가 함께 동작하며, HotSpot은 interpreter와 JIT compiler를 조합한다. 백엔드 운영에서는 heap, stack, metaspace, code cache, native memory, GC, JIT warm-up을 함께 이해해야 한다.

## 참고 출처

- [Java Virtual Machine Specification - Java SE 21](https://docs.oracle.com/javase/specs/jvms/se21/html/index.html): JVM의 class file, runtime data area, execution model을 반영했다.
- [Oracle Java 21 Tools Reference](https://docs.oracle.com/en/java/javase/21/docs/specs/man/index.html): `jcmd`, `jstack` 등 JVM 관찰 도구 사용 맥락을 반영했다.
- [Java virtual machine - Wikipedia](https://en.wikipedia.org/wiki/Java_virtual_machine): JVM이 추상 머신이며 GC/JIT 구현은 JVM 구현체에 따라 달라진다는 배경을 반영했다.

## 자체 검수

이 유닛은 bytecode, class loader, runtime data area, execution engine, interpreter, JIT, HotSpot, JNI처럼 JVM 구조 전용 개념으로 구성했다. 흔한 실수도 heap-only 관점과 warm-up 누락처럼 JVM 런타임 이해와 직접 연결된다.
