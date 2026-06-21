# Keep-Alive

## 학습 목표

HTTP Keep-Alive가 TCP 연결을 요청마다 새로 만들지 않고 재사용해 지연과 자원 비용을 줄이는 방식임을 이해한다. Persistent connection, connection pool, idle timeout, max requests, server/client timeout mismatch가 백엔드 서버에 어떤 영향을 주는지 설명할 수 있어야 한다.

## 핵심 개념

Persistent connection은 하나의 TCP 연결에서 여러 HTTP 요청/응답을 처리하는 방식이다. HTTP/1.1에서는 기본적으로 연결을 유지하며, `Connection: close`가 있으면 닫을 수 있다. 매 요청마다 TCP handshake와 TLS handshake를 반복하지 않아 지연을 줄인다.

Keep-Alive timeout은 유휴 연결을 얼마나 오래 유지할지 정한다. 서버, 로드밸런서, 클라이언트 connection pool이 각각 timeout을 가진다. 앞단 timeout이 뒤쪽보다 짧으면 클라이언트가 재사용하려던 연결이 이미 닫혀 reset 오류가 날 수 있다.

Connection pool은 HTTP client가 upstream 서버별 연결을 재사용하는 구조다. pool max size가 너무 작으면 대기 시간이 늘고, 너무 크면 upstream 서버 연결 수가 폭증한다. 백엔드 서버 간 호출에서 keep-alive와 pool 설정은 성능에 직접 영향을 준다.

HTTP/2는 하나의 연결에서 여러 stream을 multiplexing한다. HTTP/1.1 keep-alive의 head-of-line 문제를 줄이지만, 여전히 idle timeout, max concurrent streams, connection draining을 고려해야 한다.

## 동작 원리

클라이언트가 요청을 보내고 응답을 받은 뒤 연결을 닫지 않으면 같은 연결을 pool에 반환한다. 다음 요청은 pool에서 idle connection을 가져와 보낸다. 서버는 idle timeout이 지나면 연결을 닫아 file descriptor와 메모리를 회수한다.

로드밸런서가 중간에 있으면 클라이언트-로드밸런서 연결과 로드밸런서-서버 연결이 별도로 관리된다. 한쪽이 닫힌 연결을 다른 쪽이 모르고 재사용하면 502, connection reset, broken pipe가 나타날 수 있다.

배포나 scale-in 중에는 keep-alive 연결이 drain되어야 한다. 서버가 새 요청을 받지 않으면서 기존 연결의 처리 중 요청을 끝내고 닫아야 graceful shutdown이 완성된다.

## 백엔드 실무 연결

주문 API가 결제 API를 매 요청 호출하는데 HTTP client pool이 keep-alive를 쓰지 않으면 TLS handshake 비용이 커진다. 반대로 pool idle timeout이 AWS ALB idle timeout보다 길면 죽은 연결을 재사용해 간헐적 502가 발생할 수 있다.

RFC 9110은 HTTP connection 관리와 `Connection` header 의미를 설명한다. Apache HttpClient와 OkHttp 문서는 connection pooling과 keep-alive 재사용을 다룬다. 이를 적용하면 서버 간 호출 library의 pool size, idle eviction, timeout을 기본값 그대로 두지 않고 트래픽에 맞춘다.

운영 관측에서는 active connection, idle connection, connection reset, upstream 502 비율을 함께 본다. 요청 지연이 갑자기 늘 때 DB가 아니라 HTTP connection pool 고갈이 원인일 수 있다.

## 예시

```yaml
server:
  tomcat:
    keep-alive-timeout: 20s
    max-keep-alive-requests: 100
```

```java
HttpClient client = HttpClient.newBuilder()
        .connectTimeout(Duration.ofSeconds(2))
        .build();
```

## 흔한 실수

1. 클라이언트 idle timeout을 로드밸런서보다 길게 둔다.

죽은 연결 재사용으로 reset이 발생할 수 있다. 중간 장비 timeout보다 짧게 eviction한다.

2. connection pool 크기를 무제한으로 둔다.

upstream 서버와 NAT port를 압박한다. route별 max connection을 제한한다.

3. keep-alive를 끄고 서버 간 호출을 많이 한다.

handshake 비용이 누적된다. 짧고 잦은 API 호출은 연결 재사용 효과가 크다.

4. 배포 중 연결 drain을 고려하지 않는다.

기존 keep-alive 연결로 새 요청이 계속 들어올 수 있다. readiness, drain, graceful shutdown을 함께 구성한다.

## 체크 질문

- Keep-Alive가 TCP/TLS handshake 비용을 줄이는 방식은 무엇인가?
- 서버, 로드밸런서, 클라이언트 idle timeout mismatch가 만드는 증상은 무엇인가?
- Connection pool max size가 너무 작거나 클 때 각각 어떤 문제가 생기는가?
- HTTP/2 multiplexing이 HTTP/1.1 keep-alive와 다른 점은 무엇인가?

## 요약

Keep-Alive는 연결 재사용으로 HTTP 호출 지연과 자원 비용을 줄인다. 하지만 idle timeout, connection pool, 로드밸런서 drain 설정이 맞지 않으면 reset, 502, pool 고갈 같은 운영 문제가 생긴다.

## 참고 출처

- https://www.rfc-editor.org/rfc/rfc9110 : HTTP connection management와 `Connection` header 의미를 반영했다.
- https://hc.apache.org/httpcomponents-client-5.3.x/current/tutorial/html/connmgmt.html : HTTP client connection pool과 route별 연결 관리 개념을 반영했다.
- https://docs.aws.amazon.com/elasticloadbalancing/latest/application/application-load-balancers.html : 로드밸런서 idle timeout과 연결 관리 관점을 반영했다.

## 자체 검수

이 유닛은 persistent connection, keep-alive timeout, connection pool, idle timeout mismatch, connection drain처럼 연결 재사용에 특화했다. 예시와 실수도 pool 크기, ALB timeout, 배포 drain 문제에 집중되어 Timeout 일반 유닛과 다르다.
