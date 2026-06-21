# DNS

## 학습 목표

- domain name이 recursive resolver, authoritative nameserver, record, TTL을 거쳐 IP로 해석되는 과정을 설명할 수 있다.
- A, AAAA, CNAME, MX, TXT record의 용도를 구분할 수 있다.
- 백엔드 배포에서 DNS cache, TTL, failover, private DNS 문제를 진단할 수 있다.

## 핵심 개념

DNS는 사람이 읽기 쉬운 domain name을 IP 주소나 다른 record로 변환하는 분산 데이터베이스다. 클라이언트는 보통 직접 authoritative nameserver를 모두 찾아다니지 않고 recursive resolver에 질의한다.

recursive resolver는 cache를 확인하고, 없으면 root nameserver, TLD nameserver, authoritative nameserver 순서로 위임 정보를 따라간다. authoritative nameserver는 특정 zone의 최종 record를 알고 있는 서버다.

TTL(Time To Live)은 resolver가 record를 cache해도 되는 시간이다. TTL이 길면 질의량이 줄고 안정적이지만, 장애 전환이나 IP 변경 반영이 늦다. TTL이 짧으면 변경 반영은 빠르지만 resolver와 authoritative server에 질의 부하가 늘어난다.

Record type도 중요하다. A는 IPv4 주소, AAAA는 IPv6 주소, CNAME은 다른 canonical name으로 별칭을 만든다. MX는 메일 서버, TXT는 도메인 소유 검증, SPF/DKIM 같은 메타데이터에 쓰인다.

## 동작 원리

브라우저나 애플리케이션이 `api.example.com`에 접속하려면 먼저 DNS resolution이 필요하다. OS stub resolver나 런타임 DNS cache가 확인되고, 없으면 configured resolver로 질의가 나간다. resolver는 cache miss일 때 계층 구조를 따라 authoritative answer를 찾고 TTL과 함께 응답한다.

CNAME은 최종 IP가 아니다. `api.example.com CNAME lb.example.net`이면 resolver는 `lb.example.net`의 A/AAAA record를 추가로 찾아야 한다. CNAME chain이 길면 lookup 시간이 늘고, zone apex에 CNAME을 둘 수 없는 제약도 있다.

DNS 응답은 부하분산에도 쓰인다. 하나의 이름에 여러 A record를 주거나 geo DNS, latency based routing, health check 기반 record 변경을 사용할 수 있다. 하지만 resolver cache 때문에 record 변경이 모든 클라이언트에 즉시 반영되지는 않는다.

## 백엔드 실무 연결

Blue/green 배포에서 DNS를 바꿔 트래픽을 전환하려면 TTL을 미리 낮춰야 한다. 장애 당일에 TTL을 낮춰도 이미 resolver에 긴 TTL로 cache된 응답은 만료될 때까지 남을 수 있다.

내부 서비스 discovery에서도 DNS가 쓰인다. Kubernetes Service 이름은 cluster DNS를 통해 virtual IP나 endpoint로 해석된다. 애플리케이션 DNS cache TTL이 너무 길면 pod 변경이나 failover를 늦게 반영할 수 있다.

DNS 장애는 애플리케이션 로그에서 connection timeout처럼 보일 수 있다. 실제로는 connect 전에 name resolution이 지연된 것이다. HTTP client metric에서 DNS lookup time을 분리해 보면 원인을 빨리 좁힐 수 있다.

## 예시

```bash
dig api.example.com A
dig api.example.com CNAME
dig +trace api.example.com
nslookup api.example.com
```

`dig` 응답의 TTL을 확인하면 resolver cache가 얼마나 오래 남을 수 있는지 추정할 수 있다. `+trace`는 위임 경로를 따라가며 authoritative answer까지 확인한다.

## 흔한 실수

- DNS 변경이 즉시 전 세계에 반영된다고 생각한다.
  ```text
  api.example.com. 3600 IN A 203.0.113.10
  # TTL 3600이면 일부 resolver는 최대 1시간 동안 이전 값을 쓸 수 있다.
  ```
- CNAME을 IP 주소처럼 취급한다.
  ```text
  api.example.com CNAME lb.example.net
  # 최종 연결에는 lb.example.net의 A/AAAA 조회가 추가로 필요하다.
  ```
- Java DNS cache 설정을 확인하지 않는다.
  ```bash
  java -XshowSettings:properties -version 2>&1 | grep networkaddress.cache
  ```

## 체크 질문

1. recursive resolver와 authoritative nameserver는 역할이 어떻게 다른가?
2. TTL을 길게 잡으면 어떤 장점과 단점이 있는가?
3. CNAME record는 왜 추가 조회를 만들 수 있는가?
4. DNS 지연은 애플리케이션에서 어떤 종류의 timeout처럼 보일 수 있는가?

## 요약

DNS는 domain name을 record로 해석하는 계층적 분산 시스템이다. resolver cache, authoritative nameserver, record type, TTL이 동작의 핵심이다. 백엔드에서는 배포 전환, 내부 service discovery, failover, DNS lookup latency를 TTL과 cache 정책까지 포함해 설계해야 한다.

## 참고 출처

- [RFC 1034 - Domain Names Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034): DNS의 계층적 name space, resolver, name server 개념을 반영했다.
- [RFC 1035 - Domain Names Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035): DNS message와 resource record 구조를 반영했다.
- [MDN - What is DNS?](https://developer.mozilla.org/en-US/docs/Learn/Common_questions/Web_mechanics/What_is_a_domain_name): domain name과 DNS resolution의 웹 개발자 관점 설명을 반영했다.

## 자체 검수

이 유닛은 recursive resolver, authoritative nameserver, TTL, A, AAAA, CNAME, MX, TXT, cache, `dig +trace`처럼 DNS 전용 용어와 명령으로 구성했다. 흔한 실수도 TTL 전파, CNAME chain, Java DNS cache처럼 DNS 운영에서만 직접 의미가 있다.
