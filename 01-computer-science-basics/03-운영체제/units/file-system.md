# 파일 시스템

## 학습 목표

- inode, directory entry, file descriptor, page cache, fsync의 역할을 설명할 수 있다.
- 파일 쓰기가 애플리케이션 버퍼, 커널 버퍼, 디스크 반영까지 여러 단계를 거친다는 점을 이해한다.
- 백엔드에서 로그 파일, 업로드 파일, 임시 파일, append log를 안전하게 다루는 기준을 세울 수 있다.

## 핵심 개념

파일 시스템은 파일 이름, 디렉터리, 메타데이터, 데이터 블록을 관리한다. Unix 계열에서 inode는 파일의 소유자, 권한, 크기, 시간 정보, 데이터 블록 위치 같은 메타데이터를 가진다. 파일 이름은 디렉터리 엔트리가 inode를 가리키는 형태로 연결된다.

file descriptor는 열린 파일이나 socket 같은 I/O 자원을 프로세스가 참조하기 위한 정수 핸들이다. File descriptor 자료는 Unix-like 시스템에서 FD가 process-unique identifier이고 file, pipe, network socket 같은 I/O resource를 가리킬 수 있다고 설명한다. 이 내용은 로그 파일과 socket FD 관찰 설명에 반영했다.

page cache는 디스크 파일 내용을 메모리에 캐싱하는 커널 메커니즘이다. 애플리케이션이 파일을 읽으면 커널은 디스크에서 읽은 page를 cache에 보관하고, 이후 같은 파일을 다시 읽으면 디스크 없이 메모리에서 줄 수 있다. 쓰기도 먼저 page cache에 반영되고 나중에 디스크로 flush될 수 있다.

`fsync`는 파일 데이터와 메타데이터 일부를 안정 저장소에 밀어 넣는 시스템 호출이다. 단순히 `write()`가 성공했다고 전원이 나가도 디스크에 반드시 남는 것은 아니다. 데이터 내구성이 필요한 append log나 결제 원장 파일은 flush 정책을 이해해야 한다.

## 동작 원리

파일을 열면 커널은 프로세스 FD table에 항목을 만든다. 이 FD는 시스템 전역 open file table의 열린 파일 상태를 가리키고, 그 뒤 inode와 실제 파일 데이터 블록으로 이어진다. 프로세스는 FD 숫자를 read/write system call에 넘기고, 커널이 대신 파일 시스템과 디스크 I/O를 수행한다.

파일 삭제도 이름과 inode의 분리로 이해해야 한다. `rm app.log`는 디렉터리 엔트리를 제거한다. 하지만 어떤 프로세스가 그 파일 FD를 계속 열고 있으면 inode와 데이터 블록은 FD가 닫힐 때까지 남을 수 있다. 그래서 로그 파일을 삭제했는데 디스크 공간이 바로 안 돌아오는 일이 생긴다.

append write는 로그에 자주 쓰인다. 여러 프로세스/스레드가 같은 파일에 쓰면 atomic append 보장 범위와 버퍼링 정책을 알아야 한다. 애플리케이션 레벨 buffering, OS page cache, disk cache가 모두 있으므로 "로그 메서드 호출 완료"와 "디스크 영구 반영"은 같은 사건이 아니다.

파일 시스템 성능은 순차 I/O와 랜덤 I/O에서 크게 다르다. 로그처럼 뒤에 계속 붙이는 append workload는 비교적 단순하지만, 작은 파일을 많이 만들고 지우는 workload는 inode, directory lookup, metadata update 비용이 커질 수 있다.

## 백엔드 실무 연결

로그 파일을 컨테이너 내부에 계속 쌓으면 디스크가 찰 수 있다. 로그 로테이션을 해도 프로세스가 예전 파일 FD를 계속 잡고 있으면 공간이 회수되지 않는다. `lsof | grep deleted`는 이런 상황을 찾는 데 유용하다.

파일 업로드는 임시 파일, 최종 저장 위치, 원자적 rename을 함께 설계해야 한다. 업로드 중 실패한 파일을 최종 경로에 노출하지 않으려면 임시 경로에 쓰고 검증 후 rename하는 방식이 안전하다.

중요 이벤트를 파일에 append하는 경우, 성능 때문에 매 줄마다 fsync하면 throughput이 크게 떨어질 수 있다. 반대로 fsync를 너무 늦추면 장애 시 최근 데이터가 사라질 수 있다. 데이터 중요도에 맞는 flush 정책이 필요하다.

## 예시

```bash
# 프로세스가 연 파일 수 확인
ls /proc/<pid>/fd | wc -l

# 삭제됐지만 아직 열려 있는 파일 확인
lsof -p <pid> | grep deleted

# 디스크 사용량과 inode 사용량
df -h
df -i
```

`df -h`는 용량 고갈을, `df -i`는 inode 고갈을 보여준다. 작은 임시 파일을 대량 생성하는 서비스는 용량보다 inode가 먼저 고갈될 수 있다.

## 흔한 실수

- 파일 삭제가 열린 FD의 디스크 공간까지 즉시 해제한다고 생각한다.
- `write()` 성공을 영구 저장 완료로 해석한다.
- 로그 로테이션 후 애플리케이션이 파일을 다시 열도록 처리하지 않는다.
- 업로드 중인 파일을 최종 URL 경로에 바로 쓴다.
- inode 고갈을 디스크 용량 고갈과 구분하지 않는다.

## 체크 질문

1. inode와 directory entry는 각각 무엇을 담당하는가?
2. file descriptor가 process-unique handle이라는 말은 무엇을 뜻하는가?
3. page cache 때문에 `write()`와 디스크 영구 반영 사이에 어떤 차이가 생기는가?
4. 삭제된 로그 파일이 디스크 공간을 계속 차지할 수 있는 이유는 무엇인가?

## 요약

파일 시스템은 이름, inode, 데이터 블록, 열린 file descriptor를 분리해 관리한다. 읽기와 쓰기는 page cache를 거치며, `write()` 성공과 `fsync` 기반 영구 반영은 다르다. 백엔드에서는 로그 로테이션, 업로드 임시 파일, append log 내구성, FD leak, inode 고갈을 운영 관점으로 관리해야 한다.

## 참고 출처

- [File descriptor - Wikipedia](https://en.wikipedia.org/wiki/File_descriptor): FD가 프로세스 고유의 I/O 자원 핸들이며 file/socket/pipe를 가리킬 수 있다는 설명을 반영했다.
- [mmap - Wikipedia](https://en.wikipedia.org/wiki/Mmap): file-backed mapping과 page cache/demand paging 관점을 파일 I/O 설명에 참고했다.
- [The Open Group POSIX open](https://pubs.opengroup.org/onlinepubs/9699919799/functions/open.html): 파일을 열어 file descriptor를 얻는 POSIX API 모델을 반영했다.

## 자체 검수

이 유닛은 inode, directory entry, file descriptor, page cache, fsync, append, lsof deleted, inode exhaustion처럼 파일 시스템 전용 개념으로 구성했다. 예시도 열린 파일과 삭제된 로그 파일, inode 사용량 관찰이라 I/O 일반론 문서와 구별된다.
