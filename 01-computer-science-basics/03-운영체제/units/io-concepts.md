# I/O 개념

## 학습 목표

- blocking, non-blocking, synchronous, asynchronous I/O를 구분할 수 있다.
- buffer, socket, file I/O, readiness notification, timeout, backpressure의 관계를 이해한다.
- 백엔드 서버에서 DB/HTTP/파일 I/O 대기가 thread, latency, throughput에 미치는 영향을 설명할 수 있다.

## 핵심 개념

I/O는 CPU 내부 계산이 아니라 파일, 네트워크 socket, pipe, terminal, device와 데이터를 주고받는 작업이다. 백엔드 요청 처리 시간의 상당 부분은 CPU 연산보다 DB query, Redis call, HTTP call, disk read/write 같은 I/O 대기에서 발생한다.

blocking I/O는 작업이 완료될 때까지 호출한 스레드가 기다린다. socket에서 데이터가 올 때까지 `read()`가 반환하지 않거나, DB 응답이 올 때까지 worker thread가 묶이는 방식이다. non-blocking I/O는 즉시 반환하고, 지금 처리할 수 없으면 "나중에 다시 시도"하라는 상태를 준다.

synchronous/asynchronous는 완료를 누가 어떻게 이어서 처리하는가에 가깝다. synchronous 호출은 호출 흐름이 결과를 기다리거나 직접 확인한다. asynchronous 호출은 작업 완료 시 callback, future, event, completion handler 같은 방식으로 이어진다. blocking/non-blocking과 synchronous/asynchronous는 서로 다른 축이다.

buffer는 I/O 비용을 줄이기 위해 데이터를 잠시 모으는 공간이다. 애플리케이션 buffer, kernel socket buffer, TCP send/receive buffer, file page cache가 모두 관여할 수 있다. buffer가 가득 차면 write가 막히거나 실패하고, 이것이 backpressure로 이어진다.

## 동작 원리

blocking socket read에서는 스레드가 kernel에 read system call을 요청하고, 데이터가 없으면 blocked 상태가 된다. 데이터가 도착하면 kernel이 스레드를 깨워 ready 상태로 만들고, 스케줄러가 다시 CPU를 주면 read가 반환된다.

non-blocking socket은 데이터가 없을 때 기다리지 않고 `EAGAIN`/`EWOULDBLOCK` 같은 상태를 반환한다. 많은 socket을 효율적으로 다루려면 매번 모든 socket을 polling하지 않고, `select`, `poll`, `epoll`, `kqueue` 같은 readiness notification 메커니즘을 사용한다.

event loop는 readiness event를 받아 처리할 수 있는 socket만 읽고 쓴다. 적은 수의 스레드로 많은 연결을 관리할 수 있지만, event loop 안에서 CPU-heavy 작업이나 blocking call을 실행하면 전체 연결 처리가 지연된다.

timeout은 I/O 설계의 핵심이다. 외부 API가 응답하지 않을 때 무한정 기다리면 스레드, connection, memory가 고갈된다. connect timeout, read timeout, write timeout, pool acquire timeout을 별도로 설정해야 병목 위치를 좁힐 수 있다.

backpressure는 생산 속도가 소비 속도보다 빠를 때 상류에 속도 제한 신호를 주는 구조다. 메시지 큐 consumer가 느린데 producer가 계속 밀어 넣으면 queue lag와 memory가 증가한다. HTTP streaming, reactive stream, queue worker 모두 backpressure가 없으면 장애가 커진다.

## 백엔드 실무 연결

전통적인 servlet 서버는 요청 하나가 worker thread 하나를 점유하는 모델에 가깝다. DB나 외부 HTTP 호출이 blocking이면 그 시간 동안 스레드는 CPU를 쓰지 않지만 다른 요청도 처리하지 못한다. thread pool과 connection pool 크기를 함께 설계해야 한다.

Netty 같은 event loop 기반 서버는 적은 스레드로 많은 연결을 다루지만, handler에서 blocking JDBC 호출을 직접 하면 event loop가 멈춘다. blocking 작업은 별도 worker pool로 넘기거나 non-blocking client를 사용해야 한다.

파일 I/O도 latency를 만든다. 요청 중 큰 파일을 동기적으로 읽고 압축하면 worker thread와 CPU, disk I/O가 함께 묶인다. streaming response와 range request, async upload pipeline을 고려해야 한다.

## 예시

```java
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.time.Duration;
import java.util.concurrent.CompletableFuture;

class ExternalCall {
    private final HttpClient client = HttpClient.newHttpClient();

    CompletableFuture<String> fetch(String url) {
        HttpRequest request = HttpRequest.newBuilder(URI.create(url))
                .timeout(Duration.ofSeconds(2))
                .GET()
                .build();

        return client.sendAsync(request, HttpResponse.BodyHandlers.ofString())
                .thenApply(HttpResponse::body);
    }
}
```

이 코드는 async HTTP 호출과 요청 timeout을 함께 둔다. async라고 해도 timeout이 없으면 완료되지 않는 future가 쌓이고, downstream 장애가 upstream 자원 고갈로 전파될 수 있다.

## 흔한 실수

- non-blocking과 asynchronous를 같은 뜻으로 사용한다.
- event loop 안에서 blocking DB 호출을 실행한다.
- timeout 없이 외부 API를 호출한다.
- buffer가 커지면 항상 좋다고 생각한다. 큰 buffer는 지연과 메모리 사용을 늘릴 수 있다.
- backpressure 없이 producer를 계속 실행해 queue lag를 키운다.

## 체크 질문

1. blocking I/O에서 스레드는 데이터가 올 때까지 어떤 상태가 되는가?
2. non-blocking I/O와 asynchronous I/O는 어떤 축에서 다른 개념인가?
3. event loop 안에서 blocking call을 실행하면 왜 위험한가?
4. timeout과 backpressure는 downstream 장애 전파를 어떻게 줄이는가?

## 요약

I/O는 파일, socket, DB, 외부 API처럼 CPU 밖 자원과 데이터를 주고받는 작업이다. blocking/non-blocking은 호출이 기다리는지의 문제이고, synchronous/asynchronous는 완료 처리 방식의 문제다. 백엔드에서는 thread pool, connection pool, event loop, timeout, buffer, backpressure를 함께 설계해야 I/O 대기가 전체 장애로 번지는 것을 막을 수 있다.

## 참고 출처

- [File descriptor - Wikipedia](https://en.wikipedia.org/wiki/File_descriptor): socket과 file이 모두 FD 기반 I/O resource로 다뤄질 수 있다는 설명을 반영했다.
- [The Open Group POSIX read](https://pubs.opengroup.org/onlinepubs/9699919799/functions/read.html): read system call이 파일/FD에서 데이터를 읽는 POSIX I/O 모델을 반영했다.
- [Oracle Java 21 HttpClient](https://docs.oracle.com/en/java/javase/21/docs/api/java.net.http/java/net/http/HttpClient.html): Java HTTP client의 async 호출 모델을 예시에 반영했다.

## 자체 검수

이 유닛은 blocking, non-blocking, synchronous, asynchronous, socket, buffer, event loop, epoll, timeout, backpressure처럼 I/O 전용 개념을 중심으로 작성했다. 예시도 async HTTP 호출과 timeout 설정이라 파일 시스템이나 스레드 단원에 그대로 붙이면 핵심 설명이 맞지 않는다.
