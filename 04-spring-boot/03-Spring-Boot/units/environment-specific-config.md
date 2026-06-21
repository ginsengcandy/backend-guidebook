# 환경별 설정

## 학습 목표

- 환경별 설정이 local, test, staging, production의 실행 조건 차이를 property와 Bean 조건으로 분리하는 방식임을 설명할 수 있다.
- profile-specific file, profile group, config import, override priority를 이해한다.
- 백엔드에서 운영과 테스트 설정 차이로 생기는 장애를 줄일 수 있다.

## 핵심 개념

환경별 설정은 실행 환경마다 달라지는 값을 분리하는 작업이다. DB endpoint, Redis host, 외부 API base URL, log level, feature flag, actuator 노출 범위는 환경별로 달라진다.

Spring Boot는 `application-{profile}.yml`을 통해 profile별 설정을 제공한다. `spring.profiles.active=prod`이면 기본 설정과 prod 설정이 함께 로딩되고, profile 설정이 기본값을 덮을 수 있다.

Profile group은 여러 profile을 하나의 논리 profile로 묶는다. 예를 들어 `prod`가 `prod-db`, `prod-observability` 같은 하위 profile을 활성화할 수 있다.

## 동작 원리

Boot는 config data loading 단계에서 기본 문서와 profile-specific 문서를 정해진 우선순위로 읽는다. 환경 변수와 command line argument는 파일 설정을 덮어쓸 수 있다.

환경별 Bean도 `@Profile`이나 conditional annotation으로 선택할 수 있다. local에서는 fake mail sender를, prod에서는 real mail sender를 등록하는 식이다.

설정 차이는 작게 유지하는 것이 좋다. 테스트와 운영의 DB 종류가 다르거나 serialization 설정이 다르면 테스트가 운영 문제를 잡지 못한다.

## 백엔드 실무 연결

Local에서는 외부 API를 stub으로 대체할 수 있지만, staging에서는 실제 외부 sandbox를 쓰는 식으로 단계별 신뢰도를 높인다.

운영에서 debug log를 켜면 민감 정보와 로그 비용 문제가 생긴다. 환경별 log level은 꼭 리뷰한다.

환경별 설정은 배포 파이프라인의 일부다. 어떤 profile이 활성화됐는지 `/actuator/env`나 startup log에서 확인할 수 있어야 한다. 단, env endpoint에는 민감 정보 masking이 필요하다.

## 예시

```yaml
# application.yml
payment:
  timeout: 2s

---
spring:
  config:
    activate:
      on-profile: local
payment:
  base-url: http://localhost:9000/fake-payment

---
spring:
  config:
    activate:
      on-profile: prod
payment:
  base-url: ${PAYMENT_BASE_URL}
```

기본 timeout은 공유하고, 결제 API URL만 환경별로 분리한다.

## 흔한 실수

- 테스트와 운영 DB 종류를 다르게 둔다.
  ```yaml
  test: H2
  prod: PostgreSQL
  ```
- profile 활성화를 이미지 안에 고정한다.
  ```dockerfile
  ENV SPRING_PROFILES_ACTIVE=prod
  ```
- 운영 설정에 local fake adapter가 섞인다.
  ```bash
  SPRING_PROFILES_ACTIVE=prod,local
  ```

## 체크 질문

1. 환경별로 달라져야 하는 값과 달라지면 안 되는 값은 어떻게 구분하는가?
2. Profile-specific yml은 기본 application.yml과 어떤 관계로 병합되는가?
3. 운영과 테스트 DB가 다르면 어떤 종류의 버그를 놓칠 수 있는가?
4. 현재 활성 profile을 운영에서 관찰할 수 있어야 하는 이유는 무엇인가?

## 요약

환경별 설정은 실행 환경마다 달라지는 property와 Bean을 분리하는 방식이다. Spring Boot는 profile-specific config와 profile group을 제공한다. 백엔드에서는 환경 차이를 최소화하고, secret은 외부화하며, 활성 profile과 설정 override를 운영에서 추적 가능하게 해야 한다.

## 참고 출처

- [Spring Boot Reference - Profiles](https://docs.spring.io/spring-boot/reference/features/profiles.html): profile-specific file과 profile group을 반영했다.
- [Spring Boot Reference - Externalized Configuration](https://docs.spring.io/spring-boot/reference/features/external-config.html): 설정 우선순위와 환경 변수 override를 반영했다.
- [Spring Boot Actuator - Environment Endpoint](https://docs.spring.io/spring-boot/reference/actuator/endpoints.html): env endpoint와 설정 관찰 가능성을 반영했다.

## 자체 검수

이 유닛은 environment-specific config, profile-specific file, profile group, config override, fake/real adapter처럼 환경별 설정 전용 개념으로 구성했다. 예시도 local/prod 결제 URL 분리라 application.yml 구조 유닛과 구별된다.
