# 메모리 구조

## 학습 목표

- 프로세스 메모리의 text, data, heap, stack 영역을 구분할 수 있다.
- JVM의 heap, non-heap, metaspace, thread stack, direct memory를 운영체제 메모리와 연결할 수 있다.
- RSS, VSZ, native memory, heap dump, OOM 지표를 백엔드 장애 분석에 활용할 수 있다.

## 핵심 개념

프로세스 메모리는 보통 text/code, data, heap, stack 같은 영역으로 나뉘어 설명된다. text 영역에는 실행 코드가 있고, data 영역에는 초기화된 전역/static 데이터가 있으며, heap은 동적으로 할당되는 객체가 놓이는 공간이다. stack은 함수 호출마다 stack frame을 쌓아 지역 변수, 반환 주소, 호출 문맥을 보관한다.

운영체제 관점의 메모리 구조와 JVM 관점의 메모리 구조는 겹치지만 같은 말은 아니다. JVM heap은 Java 객체가 저장되는 영역이고 GC가 관리한다. non-heap에는 metaspace, code cache 같은 영역이 포함된다. 각 Java thread는 native thread stack을 가지며, NIO direct buffer나 JNI 라이브러리는 Java heap 밖의 native memory를 사용할 수 있다.

Linux는 프로세스별 메모리 정보를 `/proc/<pid>/status`, `/proc/<pid>/smaps`, `/proc/<pid>/maps` 같은 파일로 노출한다. VSZ는 가상 주소 공간 크기, RSS는 실제 물리 메모리에 올라와 있는 resident set 크기를 의미한다. 이 차이를 모르면 "가상 메모리 예약"을 "실제 메모리 사용"으로 오해할 수 있다.

Java `OutOfMemoryError`도 원인이 여러 가지다. Java heap이 꽉 찬 `Java heap space`, metaspace 부족, direct buffer memory 부족, native thread 생성 실패는 모두 다른 영역 문제다. 같은 OOM이라도 heap dump만 보면 놓치는 경우가 있다.

## 동작 원리

함수를 호출하면 stack frame이 쌓이고, 함수가 반환되면 frame이 사라진다. 재귀가 깊어지면 stack frame이 계속 쌓여 stack overflow가 발생한다. 각 스레드가 stack을 가지므로 스레드 수가 많아질수록 stack 예약/사용 메모리도 증가한다.

heap은 수명이 동적인 객체를 담는다. Java에서는 `new`로 만든 객체가 대체로 heap에 놓이고, GC가 더 이상 참조되지 않는 객체를 회수한다. 객체가 계속 참조되면 GC가 회수할 수 없어 memory leak처럼 보인다.

native memory는 JVM 밖에서 쓰는 메모리다. direct buffer, mmap, thread stack, JIT code cache, metaspace, native library allocation이 여기에 포함될 수 있다. 컨테이너 메모리 제한이 512MiB인데 `-Xmx512m`로 heap만 꽉 채우면 thread stack과 native memory가 들어갈 공간이 없어 OOMKill이 날 수 있다.

page cache도 헷갈리기 쉽다. Linux는 남는 메모리를 파일 캐시로 사용한다. `free`에서 used가 높아 보여도 available이 충분하면 즉시 장애는 아닐 수 있다. 하지만 컨테이너 제한 안에서 page cache와 프로세스 RSS가 함께 경쟁하면 압박이 생긴다.

## 백엔드 실무 연결

백엔드 서버에서 메모리 장애를 볼 때는 JVM heap만 보지 않는다. `jcmd VM.native_memory`, `jstat -gc`, heap dump, `/proc/<pid>/status`, container memory usage, OOMKill event를 함께 본다.

대용량 파일 업로드를 byte array로 한 번에 읽으면 Java heap이 급증한다. streaming으로 처리하면 heap peak를 낮출 수 있다. 반대로 NIO direct buffer를 많이 쓰면 heap dump에는 별로 안 보이는데 RSS가 증가할 수 있다.

스레드가 많아지는 장애는 CPU뿐 아니라 메모리 문제이기도 하다. 스레드마다 stack이 필요하므로 thread leak은 native memory와 scheduler 부담을 동시에 늘린다.

## 예시

```bash
# JVM heap과 GC 관찰
jstat -gc <pid> 1s

# JVM native memory tracking이 켜져 있을 때
jcmd <pid> VM.native_memory summary

# OS 관점 메모리
cat /proc/<pid>/status | grep -E 'VmSize|VmRSS|Threads'
cat /sys/fs/cgroup/memory.max 2>/dev/null
cat /sys/fs/cgroup/memory.current 2>/dev/null
```

`VmRSS`가 계속 증가하는데 heap 사용량은 안정적이면 direct memory, metaspace, thread stack, native library, mmap, page cache 영향을 의심한다.

## 흔한 실수

- `-Xmx`만 맞추면 컨테이너 메모리 제한을 안전하게 지킨다고 생각한다.
- RSS 증가를 모두 Java heap leak으로 해석한다.
- heap dump에 안 보이면 메모리 문제가 아니라고 판단한다.
- thread 수 증가가 native stack 메모리를 늘린다는 점을 놓친다.
- `free`의 used만 보고 page cache와 available을 구분하지 않는다.

## 체크 질문

1. stack과 heap은 수명과 할당 방식이 어떻게 다른가?
2. JVM heap 밖에서 RSS를 증가시킬 수 있는 메모리에는 무엇이 있는가?
3. 컨테이너에서 `-Xmx`를 memory limit와 같게 잡으면 왜 위험한가?
4. heap dump와 Native Memory Tracking은 각각 어떤 문제를 보는 데 유용한가?

## 요약

프로세스 메모리는 code/data/heap/stack 같은 영역으로 나뉘며, JVM은 그 위에서 heap, metaspace, code cache, direct memory, thread stack을 사용한다. 백엔드 메모리 장애는 Java heap만으로 설명되지 않는다. RSS, VSZ, native memory, page cache, thread count, container limit을 함께 봐야 정확히 원인을 좁힐 수 있다.

## 참고 출처

- [Linux kernel - Wikipedia](https://en.wikipedia.org/wiki/Linux_kernel): Linux가 physical/virtual memory를 관리하고 사용자 메모리가 pageable하다는 배경을 반영했다.
- [Oracle Java 21 OutOfMemoryError](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/OutOfMemoryError.html): Java OOM이 JVM 메모리 영역 부족으로 나타날 수 있음을 반영했다.
- [mmap - Wikipedia](https://en.wikipedia.org/wiki/Mmap): memory-mapped I/O와 anonymous/file-backed mapping이 native memory 관찰에 영향을 줄 수 있다는 설명을 반영했다.

## 자체 검수

이 유닛은 text, data, heap, stack, stack frame, metaspace, direct memory, RSS, VSZ, native memory처럼 메모리 구조 전용 용어로 구성했다. 예시도 JVM/OS 메모리 지표를 함께 보는 명령이라 가상 메모리나 파일 시스템 설명과 겹치더라도 초점은 프로세스 메모리 배치에 있다.
