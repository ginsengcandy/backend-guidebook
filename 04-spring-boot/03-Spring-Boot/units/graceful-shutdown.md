# Graceful Shutdown

## 학습 목표

Spring Boot의 graceful shutdown이 새 요청 차단, 기존 요청 처리, lifecycle phase, timeout, Kubernetes termination grace period와 어떻게 맞물리는지 이해한다. 배포나 스케일 인 중 진행 중인 결제, 주문 생성, 파일 업로드 요청을 중간에 끊지 않기 위한 설정과 한계를 설명할 수 있어야 한다.

## 핵심 개념

Graceful shutdown은 프로세스 종료 신호를 받았을 때 서버가 즉시 연결을 끊지 않고, 새 요청은 거부하거나 받지 않으면서 이미 처리 중인 요청에 완료 시간을 주는 방식이다. Spring Boot 공식 문서는 Tomcat, Jetty, Reactor Netty, Undertow 같은 내장 웹 서버에서 graceful shutdown을 지원하며 `server.shutdown=graceful`과 `spring.lifecycle.timeout-per-shutdown-phase`로 제어한다고 설명한다.

`SmartLifecycle`은 Spring 컨텍스트 안의 bean들이 시작과 종료 순서를 맞추는 인터페이스다. phase 값이 높은 bean은 시작 시 늦게 시작하고 종료 시 먼저 멈춘다. 메시지 consumer, scheduler, 웹 서버, DB pool 같은 리소스가 동시에 꺼질 때 순서가 틀리면 새 메시지는 계속 받는데 DB pool은 먼저 닫히는 문제가 생긴다.

Kubernetes의 종료 흐름도 중요하다. Pod 삭제 또는 롤링 업데이트가 시작되면 kubelet은 컨테이너에 SIGTERM을 보내고 `terminationGracePeriodSeconds` 동안 기다린 뒤 SIGKILL을 보낼 수 있다. readiness probe가 내려가는 시점, preStop hook, 로드밸런서 연결 제거 지연이 Spring Boot graceful timeout보다 길거나 짧으면 일부 요청이 끊길 수 있다.

## 동작 원리

종료 신호가 들어오면 Spring Boot는 애플리케이션 컨텍스트 종료를 시작한다. graceful shutdown이 켜져 있으면 웹 서버는 먼저 새 요청 수락을 중단한다. Tomcat에서는 connector가 새 요청을 받지 않도록 하고, 이미 worker thread에서 처리 중인 요청은 제한 시간 안에 끝나기를 기다린다.

그 다음 lifecycle processor가 `SmartLifecycle` bean의 stop callback을 phase 역순으로 호출한다. scheduler는 새 작업 제출을 멈추고, Kafka/RabbitMQ listener는 새 메시지 poll을 중단하며, 커넥션 풀과 executor는 진행 중 작업을 기다린 뒤 닫히는 식으로 정리된다. `spring.lifecycle.timeout-per-shutdown-phase`는 각 phase에 허용되는 대기 시간이다.

제한 시간이 지나면 아직 끝나지 않은 요청이나 작업은 강제로 중단될 수 있다. 따라서 graceful shutdown은 “모든 요청을 반드시 완료한다”가 아니라 “정해진 시간 안에서 완료 기회를 준다”에 가깝다. 긴 파일 업로드, 외부 API timeout, DB lock wait가 shutdown timeout보다 길면 여전히 실패할 수 있다.

## 백엔드 실무 연결

무중단 배포에서 graceful shutdown은 readiness, 로드밸런서 drain, 애플리케이션 timeout의 합으로 설계해야 한다. 예를 들어 주문 API의 p99 처리 시간이 2초이고 외부 결제 승인 timeout이 5초라면, shutdown phase timeout을 1초로 두면 배포 때 정상 요청도 실패한다. 반대로 120초로 길게 두면 롤링 업데이트가 느려지고 장애 노드 회수가 지연된다.

Kubernetes 문서는 컨테이너 종료 전 preStop hook을 실행하고 grace period 후 강제 종료할 수 있다고 설명한다. 이 내용을 적용하면 Spring Boot 서버는 termination grace period를 `spring.lifecycle.timeout-per-shutdown-phase`보다 충분히 길게 두고, readiness가 먼저 `DOWN`이 되어 트래픽 유입이 멈춘 뒤 SIGTERM 처리가 진행되도록 맞춘다.

Shopify Engineering은 배포와 인프라 변경에서 요청을 안전하게 흘려보내는 drain 전략의 중요성을 자주 다룬다. Spring Boot 서비스에서도 핵심은 JVM 내부 설정 하나가 아니라 로드밸런서 target deregistration delay, Kubernetes readiness, HTTP keep-alive, graceful timeout이 같은 종료 시나리오를 바라보게 만드는 것이다.

## 예시

```yaml
server:
  shutdown: graceful

spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s

management:
  endpoint:
    health:
      probes:
        enabled: true
```

```yaml
apiVersion: apps/v1
kind: Deployment
spec:
  template:
    spec:
      terminationGracePeriodSeconds: 45
      containers:
        - name: order-api
          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: 8080
```

## 흔한 실수

1. Spring Boot timeout보다 Kubernetes grace period를 짧게 둔다.

```yaml
spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s
---
terminationGracePeriodSeconds: 10
```

애플리케이션은 30초를 기다리려 하지만 kubelet이 10초 뒤 강제 종료할 수 있다. 플랫폼 grace period는 애플리케이션 shutdown timeout보다 길게 둔다.

2. 메시지 consumer를 종료 중에도 계속 poll하게 둔다.

```java
@Scheduled(fixedDelay = 1000)
void poll() {
    queueClient.receiveAndProcess();
}
```

종료가 시작됐는데 새 작업을 계속 가져오면 완료할 시간이 부족해진다. listener container의 stop, scheduler shutdown, application availability state를 이용해 새 작업 수신을 먼저 멈춘다.

3. 외부 API timeout이 shutdown timeout보다 길다.

```yaml
spring:
  lifecycle:
    timeout-per-shutdown-phase: 5s
payment:
  client:
    read-timeout: 30s
```

종료 중 결제 승인 호출이 30초까지 대기하면 5초 graceful window 안에 끝날 수 없다. 핵심 외부 호출 timeout과 shutdown timeout을 함께 조정한다.

4. readiness를 내리지 않고 SIGTERM만 믿는다.

로드밸런서가 타깃 제거를 늦게 반영하면 SIGTERM 이후에도 새 요청이 들어올 수 있다. readiness probe와 target drain 지연을 함께 검증해야 한다.

## 체크 질문

- graceful shutdown이 켜져도 요청이 실패할 수 있는 대표 상황은 무엇인가?
- `spring.lifecycle.timeout-per-shutdown-phase`와 `terminationGracePeriodSeconds`는 어떤 관계로 잡아야 하는가?
- shutdown 중 새 메시지 소비를 멈추지 않으면 어떤 장애가 생길 수 있는가?
- readiness probe는 graceful shutdown에서 어떤 역할을 하는가?

## 요약

Graceful shutdown은 새 요청과 새 작업 유입을 막고 기존 작업에 제한된 완료 시간을 주는 종료 전략이다. Spring Boot 설정, `SmartLifecycle` 종료 순서, Kubernetes grace period, 로드밸런서 drain 시간을 함께 맞춰야 배포 중 사용자 요청 실패를 줄일 수 있다.

## 참고 출처

- https://docs.spring.io/spring-boot/reference/web/graceful-shutdown.html : Spring Boot graceful shutdown 지원 서버와 `server.shutdown=graceful` 설정을 반영했다.
- https://docs.spring.io/spring-framework/reference/core/beans/factory-nature.html : lifecycle callback과 `SmartLifecycle` 종료 순서 개념을 동작 원리에 반영했다.
- https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-termination : SIGTERM, grace period, Pod 종료 흐름을 백엔드 실무 연결과 흔한 실수에 반영했다.

## 자체 검수

이 유닛은 `server.shutdown=graceful`, `SmartLifecycle`, `timeout-per-shutdown-phase`, `SIGTERM`, `terminationGracePeriodSeconds`, readiness drain처럼 종료 동작에만 필요한 용어로 구성했다. 예시도 Spring Boot 종료 설정과 Kubernetes 종료 설정의 시간 관계를 다루므로 로깅, Actuator, 외부 설정 문서에 그대로 붙일 수 없다.
