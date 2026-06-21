# 외부 설정 관리

## 학습 목표

Spring Boot에서 설정을 jar 내부가 아니라 환경변수, command line argument, config tree, Kubernetes ConfigMap/Secret, Spring Cloud Config 같은 외부 소스로 분리하는 이유를 이해한다. 프로퍼티 우선순위, 민감정보 분리, 런타임 변경 가능성, 배포 환경별 설정 drift를 운영 관점에서 설명할 수 있어야 한다.

## 핵심 개념

Externalized configuration은 애플리케이션 바이너리와 설정 값을 분리하는 방식이다. Spring Boot 공식 문서는 properties 파일, YAML, 환경변수, Java system property, command line argument 등 다양한 소스를 정해진 우선순위로 읽는다고 설명한다. 이 내용을 반영해 외부 설정 관리는 단순히 `application-prod.yml`을 만드는 작업이 아니라 “어떤 소스가 최종 값을 이기는가”를 관리하는 문제로 다룬다.

ConfigData API는 `spring.config.import`를 통해 추가 설정 소스를 가져오는 기반이다. `optional:file:`, `classpath:`, `configtree:`, `env:`, Spring Cloud Config 같은 외부 저장소가 여기에 연결된다. Kubernetes Secret을 파일로 mount하면 `configtree:/etc/secrets/` 형태로 디렉터리의 파일명을 property key로, 파일 내용을 value로 읽을 수 있다.

민감정보(secret)와 일반 설정(config)은 다르게 취급해야 한다. DB host, feature flag, timeout은 ConfigMap이나 일반 config repository에 둘 수 있지만, DB password, OAuth client secret, JWT signing key는 Secret Manager, Kubernetes Secret, Vault 같은 비밀 저장소에서 권한과 회전을 관리해야 한다. 환경변수도 프로세스 목록, crash dump, 로그에 노출될 수 있으므로 완전한 보안 경계로 보지 않는다.

`@ConfigurationProperties`는 외부 설정을 타입 안전한 객체로 바인딩한다. `@Value("${x}")`를 여러 곳에 흩뿌리면 설정 key 변경과 검증이 어려워진다. 반면 `@ConfigurationProperties(prefix = "payment")`와 validation을 쓰면 timeout, endpoint, retry count가 한 덩어리로 문서화되고 시작 시점에 잘못된 값이 드러난다.

## 동작 원리

Spring Boot 시작 시 `Environment`는 여러 `PropertySource`를 순서대로 구성한다. 같은 key가 여러 곳에 있으면 더 높은 우선순위의 값이 사용된다. 예를 들어 jar 안의 `application.yml`에 `server.port=8080`이 있어도 command line argument로 `--server.port=9090`을 넘기면 실행 인자가 최종 값을 이긴다.

`spring.config.import`는 기본 config 파일을 읽는 과정에서 외부 소스를 추가한다. `optional:` 접두어가 없는데 파일이나 서버가 없으면 애플리케이션 시작이 실패한다. 이 동작은 운영에서 중요한 설정 누락을 조기에 발견하게 해주지만, 로컬 개발에서는 optional import가 더 편할 수 있다.

Kubernetes에서는 ConfigMap과 Secret이 환경변수 또는 볼륨 파일로 컨테이너에 전달된다. 환경변수 방식은 프로세스 시작 시 값이 고정되지만, 볼륨 파일 방식은 kubelet이 갱신할 수 있다. 다만 Spring Boot가 자동으로 모든 변경을 실시간 반영하는 것은 아니므로, 설정 변경 반영 방식은 재시작, refresh scope, 별도 watcher 중 하나로 명확히 정해야 한다.

## 백엔드 실무 연결

외부 설정 관리의 실무 기준은 “같은 이미지가 dev, staging, prod에서 설정만 바꿔 실행될 수 있는가”다. 결제 API 이미지는 동일해야 하고, PG endpoint, callback URL, DB credential, logging level, feature flag만 환경별로 달라져야 한다. 이렇게 해야 이미지 재빌드 없이 rollback과 promotion이 가능하다.

Kubernetes 공식 문서는 ConfigMap이 비밀이 아닌 설정 데이터를 저장하고, Secret이 password, token, key 같은 민감 데이터를 저장한다고 설명한다. 이 구분을 Spring Boot에 적용하면 `payment.timeout`은 ConfigMap, `payment.client-secret`은 Secret으로 분리하고, 애플리케이션은 `@ConfigurationProperties`로 둘을 같은 객체에 바인딩하되 저장소 권한은 다르게 둔다.

Spring Cloud Config 문서는 중앙 config server가 여러 애플리케이션의 설정을 Git 등 backend에서 제공할 수 있다고 설명한다. 이 방식은 마이크로서비스가 많을 때 설정 변경 이력과 리뷰를 한 곳에 모으는 장점이 있지만, config server 장애가 전체 부팅 경로를 막지 않도록 캐시, fail-fast 여부, optional import 전략을 설계해야 한다.

## 예시

```yaml
# application.yml
spring:
  config:
    import:
      - optional:configtree:/etc/app/secrets/

payment:
  endpoint: ${PAYMENT_ENDPOINT:https://sandbox-pay.example.com}
  timeout: 3s
  client-secret: ${payment-client-secret}
```

```java
@ConfigurationProperties(prefix = "payment")
@Validated
public record PaymentProperties(
        @NotBlank URI endpoint,
        @NotNull Duration timeout,
        @NotBlank String clientSecret
) {
}
```

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: payment-secret
stringData:
  payment-client-secret: "replace-in-real-secret-store"
```

## 흔한 실수

1. jar 안에 운영 비밀번호를 넣는다.

```yaml
spring:
  datasource:
    password: prod-password-1234
```

jar, Docker image, artifact registry, 개발자 PC 캐시에 비밀이 남는다. 운영 secret은 외부 secret store나 Kubernetes Secret으로 주입하고 권한을 분리한다.

2. `@Value`를 여러 클래스에 흩뿌린다.

```java
@Value("${payment.timeout}")
private Duration timeout;
```

같은 설정이 여러 곳에 퍼지면 기본값, validation, 변경 영향 범위를 알기 어렵다. 관련 설정은 `@ConfigurationProperties` 클래스로 묶고 시작 시 검증한다.

3. 우선순위를 모르고 같은 key를 여러 곳에 둔다.

```yaml
# application.yml
feature:
  coupon: false
```

```bash
java -jar app.jar --feature.coupon=true
```

실행 인자가 파일 값을 덮어쓴다. 배포 시스템에서 command line argument, 환경변수, ConfigMap이 같은 key를 동시에 관리하지 않도록 소유권을 정한다.

4. optional이 아닌 외부 config import를 로컬에도 강제한다.

```yaml
spring:
  config:
    import: configserver:http://config-server:8888
```

config server가 없으면 로컬 실행과 테스트가 시작부터 실패한다. 로컬 profile은 `optional:` 또는 test 전용 설정을 분리한다.

## 체크 질문

- Spring Boot에서 같은 key가 환경변수와 `application.yml`에 모두 있을 때 무엇을 확인해야 하는가?
- ConfigMap과 Secret을 분리해야 하는 이유는 무엇인가?
- `configtree:/etc/secrets/` 방식은 어떤 파일 구조를 property로 읽는가?
- `@ConfigurationProperties`가 `@Value`보다 운영 설정 관리에 유리한 이유는 무엇인가?

## 요약

외부 설정 관리는 애플리케이션 이미지와 환경별 값을 분리하고, 프로퍼티 우선순위와 secret 저장소를 명확히 하는 작업이다. Spring Boot에서는 ConfigData, 환경변수, config tree, `@ConfigurationProperties`를 조합해 설정을 주입하고 시작 시점에 검증하는 방식이 안정적이다.

## 참고 출처

- https://docs.spring.io/spring-boot/reference/features/external-config.html : Spring Boot externalized configuration, property source 우선순위, config data import를 반영했다.
- https://kubernetes.io/docs/concepts/configuration/configmap/ : ConfigMap이 비밀이 아닌 설정 데이터를 제공하는 방식을 실무 연결에 반영했다.
- https://kubernetes.io/docs/concepts/configuration/secret/ : Secret의 용도와 민감정보 분리 필요성을 핵심 개념과 예시에 반영했다.

## 자체 검수

이 유닛은 `PropertySource`, `ConfigData`, `spring.config.import`, `configtree`, `ConfigMap`, `Secret`, `@ConfigurationProperties`처럼 외부 설정 관리 전용 개념으로 작성했다. 예시와 실수도 jar 내부 secret, 우선순위 충돌, optional import, 타입 안전 설정 바인딩에 집중되어 다른 Spring Boot 유닛과 본문을 공유하지 않는다.
