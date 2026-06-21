# 환경변수로 secret 관리

## 학습 목표

Secret을 코드와 이미지에 하드코딩하지 않고 배포 환경에서 주입해야 하는 이유를 이해한다. Environment variable, secret manager, Kubernetes Secret, rotation, least privilege, config leak 방지를 설명할 수 있어야 한다.

## 핵심 개념

Secret은 API key, DB password, OAuth client secret, JWT signing key, encryption key처럼 유출되면 인증이나 데이터 보호가 깨지는 값이다. 코드 저장소, Docker image, 문서, 로그에 넣으면 회수와 추적이 어렵다.

환경변수는 애플리케이션에 secret을 주입하는 흔한 방법이다. 하지만 환경변수도 완전한 금고가 아니다. 프로세스 dump, 잘못된 actuator/env 노출, 로그, shell history에 남을 수 있다. 그래서 secret manager와 접근 제어가 필요하다.

Secret manager는 secret 저장, 접근 권한, rotation, audit log를 제공한다. AWS Secrets Manager, GCP Secret Manager, HashiCorp Vault, Kubernetes Secret 등이 있다. 중요한 값은 중앙 저장소에서 관리하고 애플리케이션은 실행 시 주입받는다.

Rotation은 secret을 주기적으로 또는 유출 시 교체하는 절차다. DB password나 signing key를 바꾸려면 이전 값과 새 값을 일정 기간 함께 지원하거나 dual key 검증을 설계해야 한다.

## 동작 원리

배포 시스템은 secret store에서 값을 읽어 컨테이너 환경변수나 volume file로 주입한다. Spring Boot는 환경변수와 config tree를 property로 읽어 datasource password나 JWT key로 사용한다.

접근 권한은 서비스 단위로 제한한다. 주문 서비스가 결제 client secret을 읽을 수 있어도 관리자 DB password를 읽을 필요는 없다. secret store IAM policy로 최소 권한을 적용한다.

유출 탐지는 secret scanning으로 보완한다. Git pre-commit, CI, GitHub secret scanning 같은 도구가 저장소에 accidental commit된 key를 탐지한다. 탐지되면 삭제만이 아니라 rotation이 필요하다.

## 백엔드 실무 연결

`application-prod.yml`에 DB password를 넣어 Docker image로 빌드하면 registry, 개발자 PC, CI artifact에 secret이 퍼진다. 대신 `SPRING_DATASOURCE_PASSWORD`를 배포 환경에서 주입하고, secret store 접근은 runtime service account에만 부여한다.

12-Factor App은 config를 코드에서 분리하고 환경에 저장하라고 권장한다. Kubernetes 문서는 Secret을 별도 리소스로 제공하지만 base64가 암호화가 아님을 이해해야 한다. OWASP는 secret을 소스 코드와 로그에 남기지 말라고 강조한다.

## 예시

```yaml
spring:
  datasource:
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}
```

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: order-db-secret
stringData:
  DB_PASSWORD: "replace-via-secret-manager"
```

## 흔한 실수

1. Secret을 코드에 하드코딩한다.

```java
String apiKey = "sk_live_...";
```

저장소와 리뷰, 포크에 퍼진다. secret store에서 주입한다.

2. `.env` 파일을 git에 올린다.

로컬 개발 secret이 공유된다. `.gitignore`와 secret scanning을 적용한다.

3. Kubernetes Secret을 암호화된 값으로 착각한다.

기본값은 base64 인코딩이다. etcd encryption과 RBAC를 설정한다.

4. Rotation 절차 없이 secret만 교체한다.

서비스가 동시에 실패할 수 있다. dual key, rolling deployment, 검증 절차를 둔다.

## 체크 질문

- 환경변수로 secret을 주입해도 추가 보호가 필요한 이유는 무엇인가?
- Secret manager가 단순 환경변수 파일보다 제공하는 운영 장점은 무엇인가?
- Git에 secret이 커밋되면 삭제만으로 충분하지 않은 이유는 무엇인가?
- JWT signing key rotation에는 어떤 호환성 설계가 필요한가?

## 요약

Secret은 코드와 이미지에서 분리해 배포 환경에서 주입하고, secret manager와 최소 권한, audit, rotation으로 관리해야 한다. 환경변수는 주입 방식일 뿐이며 노출 방지와 회전 절차가 함께 필요하다.

## 참고 출처

- https://12factor.net/config : config와 secret을 코드에서 분리해 환경에 두는 원칙을 반영했다.
- https://kubernetes.io/docs/concepts/configuration/secret/ : Kubernetes Secret의 용도와 보안 고려사항을 반영했다.
- https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html : secret 저장, 접근 제어, rotation, scanning 기준을 반영했다.

## 자체 검수

이 유닛은 secret, environment variable, secret manager, Kubernetes Secret, rotation, secret scanning처럼 secret 관리 습관에 특화했다. 예시와 실수도 하드코딩, `.env` 커밋, Kubernetes Secret 오해, rotation 절차 문제에 집중되어 있다.
