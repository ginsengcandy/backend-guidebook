# 내장 톰캣

## 학습 목표

- Spring Boot가 WAR 배포 없이 내장 Servlet container로 애플리케이션을 실행할 수 있음을 설명할 수 있다.
- embedded Tomcat, connector, thread pool, port, context path, access log를 이해한다.
- 백엔드에서 요청 처리 스레드와 서버 설정을 운영 지표와 연결할 수 있다.

## 핵심 개념

내장 톰캣은 애플리케이션 안에 Tomcat Servlet container를 포함해 `java -jar`로 웹 서버를 실행하게 하는 방식이다. Boot web starter는 기본적으로 embedded Tomcat을 포함한다.

Tomcat connector는 네트워크 연결을 받고 HTTP 요청을 처리하는 구성 요소다. 포트, protocol, connection timeout, max connections, thread pool 설정이 요청 처리량과 대기 방식에 영향을 준다.

Spring Boot는 `server.port`, `server.servlet.context-path`, `server.tomcat.threads.max` 같은 property로 내장 서버 설정을 조정할 수 있다.

## 동작 원리

Boot 애플리케이션이 시작되면 embedded Tomcat이 생성되고, DispatcherServlet이 Servlet context에 등록된다. Tomcat은 socket 연결을 받고 worker thread에서 요청을 Servlet pipeline으로 전달한다.

요청이 많아지면 Tomcat thread pool과 connection queue가 중요해진다. 모든 worker thread가 blocking I/O로 묶이면 새 요청은 대기하거나 거절될 수 있다.

Access log를 켜면 요청 path, status, latency, remote address를 기록할 수 있다. 단, 로그량과 개인정보를 고려해야 한다.

## 백엔드 실무 연결

Kubernetes에서는 내장 톰캣이 컨테이너 안에서 직접 8080 포트를 listen한다. Service/Ingress targetPort와 `server.port`가 맞아야 한다.

Thread pool max를 무작정 늘리면 DB connection pool이나 downstream capacity를 초과해 장애를 키울 수 있다. 서버 thread, DB pool, HTTP client pool은 함께 설계한다.

Reverse proxy 뒤에서는 `server.forward-headers-strategy` 같은 설정이 필요할 수 있다. 원래 scheme/client IP를 제대로 인식하지 못하면 redirect와 로그가 틀어진다.

## 예시

```yaml
server:
  port: 8080
  servlet:
    context-path: /api
  tomcat:
    threads:
      max: 200
    accesslog:
      enabled: true
```

포트와 context path, Tomcat 최대 worker thread, access log를 설정한다.

## 흔한 실수

- 서버 thread만 늘려 처리량이 늘어난다고 생각한다.
  ```yaml
  server.tomcat.threads.max: 2000
  ```
- container targetPort와 server.port를 다르게 둔다.
  ```yaml
  targetPort: 8080
  server.port: 9090
  ```
- proxy header 처리를 빼먹는다.
  ```text
  앱이 https 요청을 http로 인식해 redirect URL 오류
  ```

## 체크 질문

1. 내장 톰캣 방식은 전통적인 WAR 배포와 어떤 실행 차이가 있는가?
2. Tomcat worker thread가 모두 blocking되면 요청 처리에 어떤 일이 생기는가?
3. 서버 thread pool과 DB connection pool을 함께 봐야 하는 이유는 무엇인가?
4. Reverse proxy 뒤에서 forwarded header 설정이 필요한 이유는 무엇인가?

## 요약

내장 톰캣은 Boot 애플리케이션을 자체 실행 가능한 웹 서버로 만든다. Connector, port, context path, worker thread, access log 설정이 요청 처리에 영향을 준다. 백엔드 운영에서는 Tomcat thread 수를 downstream pool과 함께 조정하고 proxy/header 환경을 맞춰야 한다.

## 참고 출처

- [Spring Boot Reference - Embedded Web Servers](https://docs.spring.io/spring-boot/reference/web/servlet.html#web.servlet.embedded-container): 내장 Servlet container와 설정 방식을 반영했다.
- [Spring Boot Common Application Properties - Server](https://docs.spring.io/spring-boot/appendix/application-properties/index.html): `server.*`, `server.tomcat.*` 설정을 반영했다.
- [Apache Tomcat Documentation - Connectors](https://tomcat.apache.org/tomcat-10.1-doc/config/http.html): Tomcat HTTP connector와 thread/connection 설정 배경을 반영했다.

## 자체 검수

이 유닛은 embedded Tomcat, connector, worker thread, server.port, context path, access log처럼 내장 톰캣 전용 개념으로 구성했다. 예시도 Tomcat thread/port 설정이라 Auto Configuration이나 Actuator 유닛과 구별된다.
