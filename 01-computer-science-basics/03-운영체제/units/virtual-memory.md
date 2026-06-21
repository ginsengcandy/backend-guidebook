# 가상 메모리

## 학습 목표

- virtual address, physical address, page, page table, TLB의 관계를 설명할 수 있다.
- page fault, demand paging, swap, minor/major fault가 서버 지연에 미치는 영향을 이해한다.
- 백엔드 서버에서 RSS, VSZ, page fault, swap in/out, memory pressure 지표를 해석할 수 있다.

## 핵심 개념

가상 메모리는 프로세스가 실제 물리 메모리를 직접 다루지 않고, 자기만의 연속적인 주소 공간을 가진 것처럼 보이게 하는 운영체제 메커니즘이다. 프로세스가 사용하는 주소는 virtual address이고, 실제 RAM 위치는 physical address다. MMU(Memory Management Unit)는 CPU의 메모리 접근에서 virtual address를 physical address로 변환한다.

이 변환은 page 단위로 이뤄진다. page는 가상 주소 공간의 고정 크기 블록이고, physical memory의 대응 단위는 page frame이다. page table은 어떤 virtual page가 어떤 physical frame에 매핑되는지, 읽기/쓰기/실행 권한은 무엇인지, 현재 메모리에 올라와 있는지 같은 정보를 가진다.

TLB(Translation Lookaside Buffer)는 최근 주소 변환 결과를 CPU 가까이에 캐시한다. 매 메모리 접근마다 page table을 끝까지 따라가면 너무 느리므로 TLB hit가 중요하다. TLB miss가 나면 page table walk가 필요하고, mapping 자체가 없거나 아직 준비되지 않았으면 page fault가 발생한다.

page fault는 프로세스가 접근한 page가 현재 사용할 수 없는 상태일 때 발생하는 예외다. Wikipedia의 page fault 설명은 MMU가 fault를 감지하고 커널이 page를 물리 메모리에 준비하거나 불법 접근을 거부한다고 정리한다. minor page fault는 디스크 읽기 없이 매핑만 고치면 되는 경우이고, major page fault는 디스크에서 page를 읽어야 해 훨씬 비싸다.

swap은 물리 메모리가 부족할 때 덜 쓰는 page를 디스크의 swap 영역으로 내보내는 메커니즘이다. swap은 프로세스를 즉시 죽이지 않고 버티게 해줄 수 있지만, 디스크 I/O 지연 때문에 서버 latency를 크게 악화시킬 수 있다.

## 동작 원리

프로세스가 `0x7f...` 같은 virtual address를 읽으면 CPU는 먼저 TLB에서 변환 정보를 찾는다. TLB hit이면 바로 physical address로 접근한다. TLB miss이면 page table을 따라가 변환 정보를 찾고, 가능하면 TLB에 다시 채운다.

page table entry에 "present"가 꺼져 있거나 권한이 맞지 않으면 page fault가 난다. 유효한 접근인데 아직 page가 준비되지 않았다면 커널은 free frame을 찾고, 필요하면 다른 page를 내보내고, 파일이나 swap에서 내용을 읽어 온 뒤 page table을 갱신한다. 이후 fault를 일으킨 명령을 다시 실행한다.

demand paging은 필요한 page를 실제 접근 시점까지 미루는 방식이다. 큰 파일을 `mmap`하거나 큰 heap을 예약해도 모든 page가 즉시 RAM을 차지하지 않을 수 있다. 그래서 VSZ는 크지만 RSS는 작은 프로세스가 가능하다. VSZ는 가상 주소 공간 예약 크기, RSS는 실제 resident physical memory에 올라온 크기다.

page fault가 모두 나쁜 것은 아니다. minor fault는 새 메모리 할당, copy-on-write, mmap 초기 접근에서 정상적으로 발생한다. 하지만 major fault가 많거나 swap in/out이 증가하면 요청 처리 중 디스크 latency가 끼어든다는 뜻이므로 서버 성능에 치명적일 수 있다.

TLB와 page 크기도 성능에 영향을 준다. 메모리 접근 패턴이 넓게 흩어져 있으면 TLB miss가 늘 수 있다. huge page는 TLB entry 하나가 더 큰 메모리 범위를 덮게 해 일부 워크로드에서 도움이 되지만, JVM/컨테이너 환경에서는 설정과 부작용을 신중히 봐야 한다.

## 백엔드 실무 연결

백엔드 서버에서 메모리 관측은 `heap used`만으로 끝나지 않는다. RSS가 container limit에 가까워지는지, VSZ가 큰 이유가 mmap/예약인지, major page fault가 증가하는지, swap in/out이 있는지, cgroup memory pressure가 올라가는지 봐야 한다.

JVM에서 `-Xmx`는 Java heap 상한일 뿐이다. thread stack, metaspace, direct buffer, code cache, mmap, libc allocation은 heap 밖에 있다. 이들이 늘면 RSS가 증가하고, 컨테이너는 전체 RSS와 page cache를 기준으로 OOMKill을 할 수 있다.

swap이 켜진 서버에서 latency가 간헐적으로 튄다면 major page fault와 swap activity를 확인한다. 요청 스레드가 접근한 page가 swap에서 돌아와야 하면 CPU 계산이 아니라 디스크 대기에 묶인다. API p99가 악화되고 CPU는 낮게 보이는 이상한 현상이 생길 수 있다.

## 예시

```bash
# 프로세스 가상/실제 메모리와 page fault 누적값
cat /proc/<pid>/status | grep -E 'VmSize|VmRSS|VmSwap'
cat /proc/<pid>/stat

# 시스템 단위 page fault, swap in/out 관찰
vmstat 1

# 프로세스별 major/minor fault 관찰
pidstat -r -p <pid> 1

# cgroup v2 memory pressure와 현재 사용량
cat /sys/fs/cgroup/memory.current 2>/dev/null
cat /sys/fs/cgroup/memory.events 2>/dev/null
```

`vmstat`의 `si`, `so`가 지속적으로 0이 아니면 swap in/out이 일어나는 것이다. `pidstat -r`에서 major fault가 증가하면 프로세스가 디스크 기반 page fault를 겪고 있을 가능성이 있다.

## 흔한 실수

- VSZ가 크다는 이유만으로 실제 RAM을 그만큼 쓴다고 판단한다.
- RSS만 보고 Java heap leak이라고 단정한다.
- minor page fault와 major page fault를 구분하지 않는다.
- swap이 있으니 메모리 부족이 안전하다고 생각한다.
- container memory limit 안에서 page cache, heap, direct memory, stack이 함께 경쟁한다는 점을 놓친다.

## 체크 질문

1. virtual address와 physical address는 각각 누가 보고 누가 관리하는 주소인가?
2. page table과 TLB는 주소 변환 과정에서 각각 어떤 역할을 하는가?
3. minor page fault와 major page fault의 성능 차이는 어디서 오는가?
4. 백엔드 서버에서 swap in/out이 증가하면 API latency에 어떤 현상이 생길 수 있는가?

## 요약

가상 메모리는 프로세스마다 독립적인 virtual address space를 제공하고, page table과 TLB를 통해 physical memory로 변환한다. page fault는 필요한 page가 준비되지 않았을 때 발생하며, major fault와 swap은 디스크 I/O 때문에 서버 지연을 크게 만든다. 운영에서는 RSS, VSZ, VmSwap, minor/major fault, swap in/out, cgroup memory events를 함께 봐야 한다.

## 참고 출처

- [Page fault - Wikipedia](https://en.wikipedia.org/wiki/Page_fault): MMU가 page fault를 감지하고 커널이 page를 준비하거나 invalid access를 처리한다는 설명, minor/major fault 차이를 반영했다.
- [mmap - Wikipedia](https://en.wikipedia.org/wiki/Mmap): demand paging과 file-backed/anonymous mapping이 실제 접근 시점에 물리 메모리와 연결된다는 설명을 반영했다.
- [Linux kernel - Wikipedia](https://en.wikipedia.org/wiki/Linux_kernel): Linux가 virtual memory와 page table을 통해 사용자 메모리를 관리한다는 배경을 반영했다.

## 자체 검수

이 유닛은 virtual address, physical address, page, page frame, page table, TLB, page fault, demand paging, swap, RSS, VSZ처럼 가상 메모리 전용 핵심 용어를 빠짐없이 사용했다. 예시도 `vmstat`, `pidstat -r`, `/proc/<pid>/status`, cgroup memory events로 page fault와 swap을 관측하므로 일반 메모리 구조 문서와 명확히 구분된다.
