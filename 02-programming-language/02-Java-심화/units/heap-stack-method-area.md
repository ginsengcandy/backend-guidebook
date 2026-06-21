# 힙, 스택, 메서드 영역

## 학습 목표

- JVM heap, JVM stack, stack frame, method area, metaspace를 구분할 수 있다.
- 객체, 지역 변수, method metadata, static field가 어느 영역과 관련되는지 설명할 수 있다.
- 백엔드에서 heap OOM, stack overflow, metaspace 증가, thread 수 증가를 메모리 영역 관점으로 진단할 수 있다.

## 핵심 개념

JVM runtime data area는 실행 중 필요한 데이터를 저장하는 메모리 영역이다. Heap은 객체와 배열이 생성되는 공유 영역이고, GC의 주요 관리 대상이다. 대부분의 Java 객체는 heap에 놓이며 여러 스레드가 참조할 수 있다.

JVM stack은 스레드마다 존재한다. method가 호출될 때마다 stack frame이 쌓이고, frame에는 local variables, operand stack, runtime constant pool reference, return 정보가 포함된다. method가 반환되면 frame은 제거된다.

Method area는 class metadata, runtime constant pool, method code, static field 같은 class 수준 정보를 저장하는 논리적 영역이다. HotSpot에서는 Java 8 이후 permanent generation이 제거되고 metaspace가 native memory에 할당된다.

Program counter register는 각 스레드가 현재 실행 중인 bytecode instruction 위치를 추적한다. Native method stack은 JNI 같은 native call을 위한 stack이다.

## 동작 원리

`new User()`가 실행되면 객체 메모리는 heap에 할당되고 reference가 stack frame의 local variable에 저장될 수 있다. 지역 변수 자체는 stack frame에 있지만, 그 변수가 가리키는 객체는 heap에 있을 수 있다.

재귀 호출은 매 호출마다 새 stack frame을 만든다. 종료 조건이 없거나 입력 깊이가 너무 크면 JVM stack이 가득 차 `StackOverflowError`가 발생한다. 이것은 heap이 부족한 `OutOfMemoryError: Java heap space`와 원인이 다르다.

Metaspace는 class metadata를 저장한다. 애플리케이션이 런타임에 class를 계속 생성하거나 class loader가 해제되지 않으면 metaspace가 증가할 수 있다. Proxy, bytecode generation, application server redeploy가 관련될 수 있다.

Thread 수가 늘면 stack도 늘어난다. `-Xss`는 thread stack size에 영향을 주며, thread leak은 heap보다 native memory와 scheduler 부담을 먼저 만들 수 있다.

## 백엔드 실무 연결

Heap 사용량이 늘면 GC가 자주 발생하고 pause가 늘 수 있다. Heap dump로 어떤 객체가 참조되고 있는지 확인한다. Cache, static collection, request body 누적, Hibernate persistence context가 흔한 원인이다.

Stack overflow는 트리/그래프 재귀 순회, 잘못된 equals/toString 순환 호출, serializer 순환 참조에서 발생한다. thread dump의 반복 call stack이 원인 method를 보여준다.

Metaspace 증가는 동적 proxy 생성이나 class loader leak을 의심한다. Spring/JPA/Mockito 같은 도구는 proxy class를 만들 수 있으므로 테스트나 redeploy 환경에서 주의한다.

## 예시

```bash
jcmd <pid> GC.heap_info
jcmd <pid> VM.native_memory summary
jmap -dump:format=b,file=heap.hprof <pid>
jcmd <pid> Thread.print > threads.txt
```

Heap OOM은 heap dump, stack overflow는 thread stack, metaspace 문제는 native memory/metaspace 지표를 함께 본다.

## 흔한 실수

- 지역 변수가 참조하는 객체도 stack에 있다고 생각한다.
  ```java
  User user = new User(); // reference는 frame, 객체는 heap
  ```
- thread를 무제한 만들어 stack/native memory를 고갈시킨다.
  ```java
  while (true) new Thread(task).start();
  ```
- metaspace 문제를 heap dump만으로 찾는다.
  ```bash
  jcmd <pid> VM.native_memory summary
  ```

## 체크 질문

1. Stack frame에는 어떤 정보가 들어가는가?
2. 객체와 객체 reference는 각각 어느 영역과 관련되는가?
3. Metaspace는 어떤 데이터를 저장하며 왜 native memory와 연결되는가?
4. Thread 수 증가가 heap 외 메모리에 영향을 주는 이유는 무엇인가?

## 요약

Heap은 객체 저장과 GC의 중심 영역이고, JVM stack은 스레드별 method call frame을 저장한다. Method area/metaspace는 class metadata와 static 정보를 담는다. 백엔드 장애 분석에서는 heap OOM, stack overflow, metaspace leak, thread stack 증가를 서로 다른 원인으로 구분해야 한다.

## 참고 출처

- [JVM Specification SE 21 - Runtime Data Areas](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-2.html#jvms-2.5): heap, stack, method area, pc register 등 JVM 메모리 영역 설명을 반영했다.
- [Oracle Java 21 StackOverflowError](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/StackOverflowError.html): stack overflow 원인과 오류 성격을 반영했다.
- [Oracle Java 21 OutOfMemoryError](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/OutOfMemoryError.html): heap/metaspace/native memory 부족이 OOM으로 나타날 수 있음을 반영했다.

## 자체 검수

이 유닛은 heap, JVM stack, stack frame, method area, metaspace, pc register, native method stack처럼 JVM 메모리 영역 전용 용어로 구성했다. 흔한 실수도 reference 위치, thread stack, metaspace 관찰처럼 이 주제에 직접 연결된다.
