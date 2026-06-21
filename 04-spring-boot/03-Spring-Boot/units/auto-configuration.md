# Auto Configuration

## 학습 목표

- Auto Configuration이 classpath와 조건을 기반으로 Bean 설정을 자동 등록하는 기능임을 설명할 수 있다.
- `@ConditionalOnClass`, `@ConditionalOnMissingBean`, condition evaluation report를 이해한다.
- 백엔드에서 자동 설정이 왜 적용되었거나 적용되지 않았는지 진단할 수 있다.

## 핵심 개념

Spring Boot Auto Configuration은 애플리케이션 classpath, property, 기존 Bean 존재 여부를 보고 필요한 Bean을 자동 등록한다. 예를 들어 web starter가 있으면 Spring MVC와 embedded servlet container 관련 Bean이 구성된다.

자동 설정은 조건부다. 특정 class가 있을 때, 특정 property가 있을 때, 사용자가 같은 타입 Bean을 직접 정의하지 않았을 때만 활성화된다. 그래서 "마법"이 아니라 조건 기반 configuration 모음이다.

`@SpringBootApplication`은 `@EnableAutoConfiguration`을 포함한다. Boot는 자동 설정 후보를 읽고 condition을 평가해 적용한다.

## 동작 원리

Boot 시작 시 AutoConfiguration import selector가 자동 설정 class 목록을 가져온다. 각 class의 condition이 평가되고, 통과한 설정이 BeanDefinition을 등록한다.

사용자가 직접 Bean을 등록하면 `@ConditionalOnMissingBean` 조건 때문에 기본 자동 설정 Bean이 물러나는 경우가 많다. 이것이 Boot의 "convention over configuration"과 customization 지점이다.

Condition evaluation report를 보면 어떤 자동 설정이 match/mismatch 되었는지 확인할 수 있다. `--debug` 실행이나 Actuator conditions endpoint가 도움이 된다.

## 백엔드 실무 연결

DataSource 자동 설정은 JDBC driver, URL, username/password property를 보고 동작한다. 설정이 누락되면 부팅 실패가 발생한다.

Security starter를 추가했더니 모든 endpoint가 인증을 요구하는 것은 자동 설정이 적용된 결과다. 의도하지 않은 starter 추가는 애플리케이션 동작을 바꿀 수 있다.

사용자 정의 ObjectMapper Bean을 등록하면 Boot 기본 Jackson 설정 일부가 바뀔 수 있다. Bean override와 customization hook을 구분한다.

## 예시

```bash
java -jar app.jar --debug
```

debug mode는 condition evaluation report를 출력해 어떤 auto configuration이 적용되었는지 확인하게 해준다.

## 흔한 실수

- Starter 추가가 자동 설정을 바꾼다는 점을 놓친다.
  ```gradle
  implementation("spring-boot-starter-security")
  ```
- 사용자 Bean이 기본 자동 설정을 대체한다는 점을 모른다.
  ```java
  @Bean ObjectMapper objectMapper() { return new ObjectMapper(); }
  ```
- 자동 설정 실패를 Spring 전체 문제로만 본다.
  ```text
  DataSourceAutoConfiguration matched but property missing
  ```

## 체크 질문

1. Auto Configuration은 어떤 조건을 보고 Bean을 등록하는가?
2. `@ConditionalOnMissingBean`은 사용자 커스터마이징에 어떤 역할을 하는가?
3. Starter 추가가 애플리케이션 동작을 바꿀 수 있는 이유는 무엇인가?
4. Condition evaluation report는 어떤 문제를 진단할 때 유용한가?

## 요약

Auto Configuration은 classpath, property, Bean 존재 여부를 조건으로 Spring 설정을 자동 등록한다. 사용자는 starter와 property만으로 기본 기능을 얻고, 필요한 Bean을 직접 정의해 기본 설정을 대체할 수 있다. 적용 여부는 condition report로 확인한다.

## 참고 출처

- [Spring Boot Reference - Auto-configuration](https://docs.spring.io/spring-boot/reference/using/auto-configuration.html): Boot 자동 설정의 목적과 exclusion/debug 방법을 반영했다.
- [Spring Boot Reference - Creating Your Own Auto-configuration](https://docs.spring.io/spring-boot/reference/features/developing-auto-configuration.html): conditional annotation과 자동 설정 동작 원리를 반영했다.
- [Spring Boot Actuator - Conditions](https://docs.spring.io/spring-boot/reference/actuator/endpoints.html): conditions endpoint로 자동 설정 평가 결과를 확인하는 방식을 반영했다.

## 자체 검수

이 유닛은 auto configuration, conditional, classpath, missing bean, condition evaluation report처럼 Boot 자동 설정 전용 개념으로 구성했다. 예시도 `--debug` 조건 리포트라 일반 Configuration 유닛과 구별된다.
