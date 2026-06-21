# IP, Port

## 학습 목표

- IP 주소와 port가 각각 host 식별과 process/service 식별에 어떻게 쓰이는지 설명할 수 있다.
- IPv4, IPv6, private IP, NAT, loopback, ephemeral port를 구분할 수 있다.
- 백엔드 배포에서 bind address, security group, container port, service port 문제를 진단할 수 있다.

## 핵심 개념

IP 주소는 네트워크에서 host나 interface를 식별하는 주소다. IPv4는 32-bit 주소이고, IPv6는 128-bit 주소다. `127.0.0.1`은 loopback 주소라 자기 자신을 가리키고, `0.0.0.0`에 bind하면 모든 IPv4 interface에서 들어오는 연결을 받을 수 있다.

Port는 한 host 안에서 어떤 애플리케이션 endpoint로 보낼지 구분하는 번호다. TCP와 UDP는 각각 독립적인 port 공간을 가진다. `1.2.3.4:443`은 1.2.3.4의 TCP 443번 서비스처럼 해석된다.

Private IP는 사설 네트워크 안에서 쓰는 주소이고 인터넷에서 직접 라우팅되지 않는다. NAT는 내부 private IP/port와 외부 public IP/port를 매핑해 외부 통신을 가능하게 한다. 이 때문에 서버 로그의 remote address가 실제 사용자 IP가 아니라 NAT, proxy, load balancer IP일 수 있다.

Ephemeral port는 클라이언트가 outbound connection을 만들 때 임시로 할당받는 port다. 외부 API를 짧은 연결로 과도하게 호출하면 ephemeral port 고갈이나 TIME_WAIT 증가가 문제가 될 수 있다.

## 동작 원리

서버 애플리케이션은 socket을 만들고 IP와 port에 bind한 뒤 listen한다. `127.0.0.1:8080`에만 bind하면 같은 머신에서만 접근할 수 있고, 외부 traffic은 들어오지 못한다. 컨테이너에서는 프로세스가 컨테이너 내부 `0.0.0.0:8080`에 listen해도 host나 Kubernetes Service가 올바르게 연결해야 외부에서 접근된다.

클라이언트가 서버에 연결하면 4-tuple이 생긴다. TCP 연결은 source IP, source port, destination IP, destination port로 식별된다. 같은 클라이언트가 같은 서버 443번으로 여러 연결을 만들 수 있는 이유는 source port가 달라지기 때문이다.

방화벽, security group, network ACL은 IP와 port 기준으로 허용/차단한다. 애플리케이션이 정상 listen 중이어도 security group이 닫혀 있으면 외부에서는 timeout이 난다. 반대로 port는 열려 있지만 프로세스가 listen하지 않으면 connection refused가 난다.

## 백엔드 실무 연결

Spring Boot가 `server.address=127.0.0.1`로 떠 있으면 컨테이너 바깥에서 접근할 수 없다. 개발 PC에서는 동작하지만 배포 환경에서 health check가 실패하는 전형적인 bind address 문제다.

Kubernetes에는 containerPort, Service port, targetPort, nodePort, ingress listener가 따로 있다. 포트 이름과 숫자가 한 단계라도 어긋나면 애플리케이션은 정상인데 트래픽이 도달하지 않는다.

outbound HTTP client를 매 요청 새로 만들고 connection reuse를 못 하면 ephemeral port와 TIME_WAIT가 증가한다. 이 문제는 remote API 장애가 아니라 클라이언트 쪽 port 자원 고갈로 보일 수 있다.

## 예시

```bash
# 어떤 주소/포트에 listen 중인지 확인
ss -ltnp

# 외부 연결의 4-tuple 확인
ss -tan dst :443

# 로컬에서 포트 접근 확인
curl -v http://127.0.0.1:8080/actuator/health
```

`LISTEN 127.0.0.1:8080`이면 외부 interface로 들어온 요청은 받지 않는다. 배포 서버에서는 `0.0.0.0:8080` 또는 명시한 service interface가 필요한지 확인한다.

## 흔한 실수

- `localhost`에 bind한 서버를 외부에서 접근하려 한다.
  ```yaml
  server:
    address: 127.0.0.1 # 컨테이너 외부 health check가 실패할 수 있다.
  ```
- container port와 service targetPort를 혼동한다.
  ```yaml
  ports:
    - port: 80
      targetPort: 8081 # 앱은 8080인데 targetPort가 다르면 실패한다.
  ```
- 실제 client IP를 remote address로 바로 믿는다.
  ```text
  remoteAddr=10.0.1.25 # 로드밸런서 IP일 수 있다.
  ```

## 체크 질문

1. IP와 port는 각각 무엇을 식별하는가?
2. `127.0.0.1`과 `0.0.0.0` bind는 어떤 차이가 있는가?
3. TCP 연결을 식별하는 4-tuple은 무엇인가?
4. ephemeral port 고갈은 어떤 호출 패턴에서 발생할 수 있는가?

## 요약

IP는 host/interface를, port는 같은 host 안의 service endpoint를 식별한다. 서버는 bind address와 listen port를 열어야 하고, 클라이언트 연결은 source/destination IP와 port 조합으로 구분된다. 백엔드 배포에서는 NAT, proxy, container port, service targetPort, security group, ephemeral port를 함께 확인해야 한다.

## 참고 출처

- [RFC 791 - Internet Protocol](https://www.rfc-editor.org/rfc/rfc791): IPv4 datagram과 addressing 개념을 반영했다.
- [RFC 8200 - Internet Protocol, Version 6](https://www.rfc-editor.org/rfc/rfc8200): IPv6 주소 체계와 packet 처리 배경을 반영했다.
- [RFC 9293 - TCP](https://www.rfc-editor.org/rfc/rfc9293): TCP connection이 endpoint 주소와 port 조합으로 식별되는 설명을 반영했다.

## 자체 검수

이 유닛은 IP address, port, bind address, loopback, NAT, ephemeral port, 4-tuple, targetPort처럼 IP/Port 전용 개념을 중심으로 작성했다. 흔한 실수도 bind와 Kubernetes port mapping처럼 이 주제에서만 의미 있는 사례다.
