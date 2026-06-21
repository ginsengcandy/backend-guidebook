# Profile

## 학습 목표

- Spring Profile이 환경별 Bean과 설정을 선택하는 조건임을 설명할 수 있다.
- active profile, profile-specific property, `@Profile`을 이해한다.
- 백엔드에서 local/dev/stage/prod 설정을 안전하게 분리할 수 있다.

## 핵심 개념

Profile은 특정 환경이나 실행 조건에서만 Bean이나 설정이 활성화되도록 하는 Spring 기능이다. local, test, dev, staging, prod 같은 환경을 나눌 때 사용한다.

Active profile은 현재 활성화된 profile 목록이다. `spring.profiles.active=prod`처럼 설정하거나 환경 변수/command line으로 지정할 수 있다. Profile별 property 파일은 환경별 DB URL, cache 설정, log level을 분리한다.

`@Profile`은 Bean 등록 조건으로 작동한다. 특정 profile에서만 fake payment gateway를 등록하거나, prod에서만 실제 adapter를 등록할 수 있다.

## 동작 원리

컨테이너는 BeanDefinition을 처리할 때 profile 조건을 평가한다. 현재 active profile과 맞지 않는 Bean은 등록되지 않는다.

Property resolution에서도 profile-specific document가 적용된다. 같은 key가 여러 property source에 있으면 우선순위 규칙에 따라 값이 결정된다.

Profile은 보안 경계가 아니다. prod secret을 dev profile 파일에 넣지 않는다고 안전한 것이 아니라, secret은 secret manager나 환경 변수 등 별도 관리가 필요하다.

## 백엔드 실무 연결

로컬에서는 H2나 Testcontainers를 쓰고 운영에서는 PostgreSQL을 쓰는 설정을 profile로 나눌 수 있다. 하지만 DB 종류가 다르면 SQL dialect 차이를 놓칠 수 있으므로 통합 테스트는 운영 DB와 최대한 맞춘다.

결제 adapter는 local profile에서 fake, prod profile에서 real 구현을 등록할 수 있다. 프로필 오설정으로 prod에서 fake가 뜨지 않도록 startup validation과 health check를 둔다.

테스트에서는 `@ActiveProfiles("test")`로 test property를 적용한다. 단, profile이 많아지면 조합 폭발이 생기므로 config property와 conditional bean을 함께 정리한다.

## 예시

```java
@Bean
@Profile("local")
PaymentGateway fakePaymentGateway() {
    return new FakePaymentGateway();
}

@Bean
@Profile("prod")
PaymentGateway realPaymentGateway() {
    return new RealPaymentGateway();
}
```

환경에 따라 같은 `PaymentGateway` 계약의 다른 구현을 등록한다.

## 흔한 실수

- prod에서 local profile을 함께 활성화한다.
  ```bash
  SPRING_PROFILES_ACTIVE=prod,local
  ```
- Profile로 secret 관리를 대신하려 한다.
  ```yaml
  payment.api-key: real-secret
  ```
- 환경 차이가 너무 커서 테스트가 운영을 대표하지 못한다.
  ```text
  test=H2, prod=PostgreSQL
  ```

## 체크 질문

1. Active profile은 Bean 등록과 property loading에 어떤 영향을 주는가?
2. `@Profile`을 외부 adapter 선택에 사용할 때 어떤 검증이 필요한가?
3. Profile과 secret management는 왜 같은 문제가 아닌가?
4. 테스트 DB와 운영 DB가 다르면 어떤 종류의 버그를 놓칠 수 있는가?

## 요약

Profile은 환경별 Bean과 설정을 선택하는 Spring 기능이다. local/dev/prod 차이를 표현하는 데 유용하지만, secret 관리나 운영 검증을 대신하지는 않는다. 백엔드에서는 profile 조합, fake/real adapter, DB 차이, startup validation을 함께 관리해야 한다.

## 참고 출처

- [Spring Framework Reference - Bean Definition Profiles](https://docs.spring.io/spring-framework/reference/core/beans/environment.html#beans-definition-profiles): `@Profile`과 active profile 동작을 반영했다.
- [Spring Boot Reference - Profiles](https://docs.spring.io/spring-boot/reference/features/profiles.html): Boot profile-specific configuration과 active profile 설정을 반영했다.
- [Spring Framework Reference - Environment Abstraction](https://docs.spring.io/spring-framework/reference/core/beans/environment.html): Environment가 profiles/properties를 제공하는 구조를 반영했다.

## 자체 검수

이 유닛은 Profile, active profile, profile-specific property, `@Profile`, fake/real adapter처럼 Spring Profile 전용 개념으로 구성했다. 예시도 local/prod 결제 gateway 선택이라 Configuration 일반 유닛과 구별된다.
