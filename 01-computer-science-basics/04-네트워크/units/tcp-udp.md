# TCP / UDP

## 학습 목표

- TCP의 connection, sequence number, ACK, retransmission, flow control, congestion control을 설명할 수 있다.
- UDP의 datagram, connectionless, loss tolerance, low overhead 특성을 이해한다.
- 백엔드에서 HTTP, DB connection, DNS, metrics 전송에 TCP/UDP 선택이 어떻게 드러나는지 설명할 수 있다.

## 핵심 개념

TCP는 연결 지향 전송 프로토콜이다. 애플리케이션은 byte stream을 쓰지만, TCP는 내부적으로 segment를 만들고 sequence number와 ACK를 이용해 순서와 신뢰성을 맞춘다. 손실이 감지되면 retransmission을 수행하고, receiver window로 수신자가 감당 가능한 양을 알려 flow control을 한다.

UDP는 연결을 만들지 않고 datagram을 보낸다. 순서 보장, 재전송, 중복 제거를 기본으로 제공하지 않는다. 대신 header가 작고 상태 관리가 적어 DNS 질의, 실시간 음성/영상, 일부 metrics 전송처럼 약간의 손실을 허용하거나 애플리케이션이 재시도/검증을 직접 할 수 있는 경우에 쓰인다.

TCP의 신뢰성은 "실패하지 않는다"가 아니라 "전송 계층이 손실과 순서를 최대한 복구한다"에 가깝다. 연결은 timeout, reset, half-open, retransmission 지연, head-of-line blocking 같은 문제를 여전히 가진다.

## 동작 원리

TCP 연결은 보통 3-way handshake로 시작한다. 클라이언트가 SYN을 보내고, 서버가 SYN-ACK로 응답하며, 클라이언트가 ACK를 보내면 양쪽은 sequence number를 기준으로 byte stream을 주고받는다. 연결 종료는 FIN/ACK 흐름을 거치거나 RST로 비정상 종료될 수 있다.

TCP는 segment가 유실되면 ACK 패턴과 timeout을 이용해 재전송한다. 네트워크가 혼잡하면 congestion window를 조절해 전송량을 줄인다. 그래서 한 요청의 packet loss는 단순히 "패킷 하나 다시 보냄"에서 끝나지 않고 latency 증가와 throughput 저하로 보인다.

UDP는 보낸 datagram이 상대에게 도착했는지 모른다. 수신 쪽 socket buffer가 차거나 중간 네트워크에서 버려져도 전송자는 기본적으로 알 수 없다. 필요한 경우 애플리케이션 프로토콜이 request id, timeout, retry, deduplication을 직접 설계한다.

## 백엔드 실무 연결

HTTP/1.1과 HTTP/2는 일반적으로 TCP 위에서 동작한다. 그래서 API 서버의 지연은 TCP handshake, TLS handshake, connection reuse, packet loss, retransmission의 영향을 받는다. DB 연결도 대부분 TCP connection pool 위에서 유지되므로 pool exhaustion과 TCP timeout을 함께 봐야 한다.

DNS는 전통적으로 UDP 53번을 주로 쓰지만 응답이 크거나 zone transfer 같은 경우 TCP를 사용할 수 있다. "DNS는 무조건 UDP"라고 외우면 큰 응답, DNSSEC, truncation 이후 TCP fallback을 놓친다.

metrics나 로그를 UDP로 보내면 전송 경로의 부하를 줄일 수 있지만, 손실 가능성을 받아들여야 한다. 결제 승인, 주문 생성, 재고 차감처럼 정확성이 필요한 요청에는 애플리케이션 레벨 ACK와 재시도만으로 UDP를 쉽게 선택하지 않는다.

## 예시

```bash
# TCP 연결 상태 확인
ss -tan | grep ':443'

# retransmission 같은 TCP 지표 확인
netstat -s | grep -i retrans

# UDP socket 확인
ss -uan
```

API p99가 튀는데 애플리케이션 CPU가 낮다면 TCP retransmission, remote timeout, connection pool wait를 함께 본다.

## 흔한 실수

- TCP를 쓰면 timeout이 필요 없다고 생각한다.
  ```java
  // 나쁜 예: timeout 없는 외부 호출은 스레드를 오래 붙잡을 수 있다.
  HttpRequest request = HttpRequest.newBuilder(uri).GET().build();
  ```
- UDP를 쓰면서 중복과 손실을 고려하지 않는다.
  ```text
  metric: order.created.count +1
  # UDP 손실이 있어도 괜찮은 집계인지 먼저 정해야 한다.
  ```
- 연결 수 증가를 애플리케이션 요청 수로만 해석한다.
  ```bash
  ss -tan state time-wait | wc -l
  ```

## 체크 질문

1. TCP sequence number와 ACK는 어떤 문제를 해결하는가?
2. UDP가 DNS나 metrics에 쓰이기 쉬운 이유는 무엇인가?
3. TCP retransmission이 API latency에 어떤 식으로 보일 수 있는가?
4. connection pool과 TCP connection은 어떤 관계가 있는가?

## 요약

TCP는 연결과 byte stream, 순서, 재전송, flow/congestion control을 제공한다. UDP는 datagram 중심이며 신뢰성을 애플리케이션이나 상위 프로토콜에 맡긴다. 백엔드에서는 HTTP/DB 연결의 지연, DNS 질의, metrics 전송, timeout 정책을 TCP/UDP 특성과 함께 봐야 한다.

## 참고 출처

- [RFC 9293 - Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293): TCP의 reliable ordered byte stream, sequence number, ACK, connection state를 반영했다.
- [RFC 768 - User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768): UDP의 datagram 중심 구조와 최소한의 transport 기능을 반영했다.
- [MDN - An overview of HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Overview): HTTP가 transport layer 위에서 요청/응답을 주고받는다는 설명을 TCP 연결 맥락에 반영했다.

## 자체 검수

이 유닛은 sequence number, ACK, retransmission, flow control, congestion control, datagram, connectionless처럼 TCP/UDP 전용 용어를 중심으로 구성했다. 흔한 실수도 timeout 없는 TCP 호출과 UDP 손실 허용 여부처럼 전송 계층 선택에 직접 연결된다.
