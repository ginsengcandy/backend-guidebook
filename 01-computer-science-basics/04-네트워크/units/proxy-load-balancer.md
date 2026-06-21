# 프록시, 로드밸런서

## 학습 목표

- forward proxy, reverse proxy, load balancer의 역할 차이를 설명할 수 있다.
- L4/L7 load balancing, health check, sticky session, TLS termination, upstream을 구분할 수 있다.
- 백엔드에서 client IP, timeout, retry, header forwarding, uneven traffic 문제를 진단할 수 있다.

## 핵심 개념

프록시는 클라이언트와 서버 사이에서 요청을 대신 전달하는 중간자다. Forward proxy는 클라이언트 쪽을 대신해 외부 서버로 나가며, reverse proxy는 서버 앞단에서 클라이언트 요청을 받아 내부 upstream 서버로 전달한다.

로드밸런서는 여러 backend instance에 트래픽을 분산한다. L4 load balancer는 TCP/UDP 연결 수준에서 분산하고, L7 load balancer는 HTTP header, path, host 같은 애플리케이션 정보를 보고 routing할 수 있다.

Health check는 backend가 받을 준비가 되었는지 확인하는 절차다. 단순 TCP port open 확인은 프로세스 생존만 확인하고, HTTP `/health`는 DB/cache dependency까지 포함할 수 있다. 무엇을 health로 볼지에 따라 장애 전파와 트래픽 제외 시점이 달라진다.

NGINX 공식 문서는 reverse proxy와 HTTP load balancing 설정을 제공하며 upstream server group으로 요청을 분산하는 모델을 설명한다. 이 유닛은 이를 `upstream`, `proxy_pass`, health/timeout/header 전달 사례에 반영했다.

## 동작 원리

Reverse proxy는 client connection을 받고, 내부 upstream으로 새 connection을 만들거나 pool에서 재사용한다. 이때 원래 client IP, scheme, host 정보를 header로 전달할 수 있다. 대표적으로 `X-Forwarded-For`, `X-Forwarded-Proto`, `Host`가 있다.

Load balancing algorithm은 round-robin, least connections, hash, weighted 방식이 있다. Round-robin은 단순하지만 요청 처리 시간이 크게 다르면 특정 서버에 긴 요청이 쌓일 수 있다. Least connections는 현재 연결 수가 적은 서버를 고르지만 HTTP keep-alive나 long polling에서 해석이 달라질 수 있다.

TLS termination은 proxy/load balancer에서 TLS를 끝내고 내부로 HTTP 또는 다시 TLS를 전달하는 구조다. 이 위치가 보안 경계가 된다. termination 이후 앱이 scheme을 알 수 있게 forwarded header를 전달해야 redirect와 cookie Secure 판단이 맞다.

Timeout은 proxy와 backend 양쪽에 있다. proxy read timeout이 앱 처리 시간보다 짧으면 앱은 처리 중인데 proxy가 504를 반환할 수 있다. 반대로 너무 길면 장애 backend에 connection이 오래 묶인다.

## 백엔드 실무 연결

무중단 배포에서는 readiness check가 중요하다. 새 파드가 port만 열렸다고 바로 트래픽을 받으면 warm-up, migration, cache load가 끝나기 전에 5xx를 만들 수 있다.

Client IP 기반 rate limiting을 할 때는 proxy header 신뢰 범위를 제한해야 한다. 외부 사용자가 임의로 `X-Forwarded-For`를 넣을 수 있으므로, 신뢰하는 load balancer가 마지막으로 붙인 값만 사용한다.

Sticky session은 세션 저장소를 공유하지 않는 legacy 앱에서 도움이 되지만, 특정 서버에 사용자가 몰리고 장애 시 세션이 사라질 수 있다. 가능한 경우 shared session store나 stateless token 설계를 검토한다.

## 예시

```nginx
upstream app_servers {
    server 10.0.1.10:8080;
    server 10.0.1.11:8080;
}

server {
    listen 443 ssl;

    location / {
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto https;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_pass http://app_servers;
    }
}
```

이 설정은 reverse proxy가 HTTPS 요청을 받고 내부 upstream 서버에 HTTP로 전달한다. 애플리케이션은 forwarded header를 통해 원래 scheme과 client chain을 알 수 있다.

## 흔한 실수

- proxy timeout이 앱 timeout보다 짧아 504를 만든다.
  ```nginx
  proxy_read_timeout 1s; # 앱 정상 처리 시간이 3초면 proxy가 먼저 끊는다.
  ```
- `X-Forwarded-For` 첫 값을 무조건 client IP로 믿는다.
  ```java
  String clientIp = header.split(",")[0]; // 신뢰 proxy 체인 검증 필요
  ```
- health check가 너무 얕아 죽은 dependency를 가진 서버에 트래픽을 보낸다.
  ```http
  GET /health -> 200
  # DB 연결은 이미 실패 중일 수 있다.
  ```

## 체크 질문

1. Forward proxy와 reverse proxy는 누구를 대신하는가?
2. L4와 L7 load balancer는 어떤 정보로 routing하는가?
3. TLS termination 위치가 애플리케이션 redirect에 영향을 주는 이유는 무엇인가?
4. readiness check와 liveness check를 분리해야 하는 이유는 무엇인가?

## 요약

프록시는 요청을 중계하고, 로드밸런서는 여러 backend로 트래픽을 분산한다. Reverse proxy, L4/L7 routing, upstream, health check, TLS termination, forwarded header, timeout은 백엔드 운영의 핵심 요소다. 설정 하나가 client IP, redirect, cookie, 장애 전파, 배포 안정성에 직접 영향을 준다.

## 참고 출처

- [NGINX Docs - NGINX Reverse Proxy](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/): reverse proxy와 upstream 전달 설정을 예시에 반영했다.
- [NGINX Docs - HTTP Load Balancing](https://docs.nginx.com/nginx/admin-guide/load-balancer/http-load-balancer/): upstream server group과 load balancing 방식 설명을 반영했다.
- [RFC 7239 - Forwarded HTTP Extension](https://www.rfc-editor.org/rfc/rfc7239): proxy가 원래 client/proto/host 정보를 전달하는 표준 header 개념을 반영했다.

## 자체 검수

이 유닛은 forward proxy, reverse proxy, L4/L7, upstream, health check, sticky session, TLS termination, forwarded header처럼 프록시/로드밸런서 전용 개념으로 구성했다. 흔한 실수도 proxy timeout, client IP header 신뢰, health check 깊이처럼 이 주제의 운영 실패 사례다.
