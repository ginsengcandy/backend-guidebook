# Configuration

## 학습 목표

- `@Configuration`과 `@Bean`이 Java 기반 Bean 설정을 제공한다는 점을 설명할 수 있다.
- full configuration, lite mode, proxyBeanMethods, externalized configuration을 이해한다.
- 백엔드에서 외부 라이브러리 객체와 환경별 설정 Bean을 명확히 등록할 수 있다.

## 핵심 개념

`@Configuration`은 Bean 정의를 담는 설정 클래스임을 나타낸다. `@Bean` method는 반환 객체를 Spring Bean으로 등록한다. 직접 수정할 수 없는 외부 라이브러리 class를 Bean으로 등록할 때 자주 쓴다.

Full `@Configuration` class는 CGLIB proxy를 통해 `@Bean` method 간 호출이 singleton Bean을 보장하도록 처리된다. `proxyBeanMethods=false`는 이 프록시를 끄는 옵션으로, Bean method 간 직접 호출에 의존하지 않는 설정에서 startup 비용을 줄일 수 있다.

설정값은 코드에 하드코딩하지 않고 `application.yml`, 환경 변수, command line argument 등 externalized configuration으로 둔다. `@ConfigurationProperties`는 관련 property를 타입 안전하게 묶는다.

## 동작 원리

컨테이너는 설정 클래스를 읽고 `@Bean` method를 BeanDefinition으로 등록한다. 필요한 시점에 method를 호출해 Bean instance를 만든다.

`@Bean` method 파라미터에도 다른 Bean을 받을 수 있다. 이 방식은 method 내부에서 context를 조회하지 않고도 의존성을 명시한다.

Configuration class가 너무 많은 책임을 가지면 설정도 god class가 된다. DataSource, Security, Messaging, Client 설정은 관심사별로 나누는 것이 읽기 쉽다.

## 백엔드 실무 연결

외부 HTTP client, ObjectMapper, Clock, PasswordEncoder 같은 infrastructure 객체는 `@Configuration`에서 Bean으로 등록하기 좋다. 이렇게 하면 테스트에서 대체 Bean을 넣기 쉽다.

운영 secret을 설정 클래스에 하드코딩하면 안 된다. 환경 변수, secret manager, config server 같은 외부 설정으로 주입한다.

`@Bean` method 안에서 조건 없이 네트워크 연결을 수행하면 부팅 시 외부 장애에 민감해진다. 객체 생성과 실제 connection 검증 시점을 분리한다.

## 예시

```java
@Configuration
class TimeConfig {
    @Bean
    Clock clock() {
        return Clock.systemUTC();
    }
}
```

`Clock`을 Bean으로 두면 서비스 코드에서 현재 시간을 직접 호출하지 않고 테스트에서 고정 Clock으로 교체할 수 있다.

## 흔한 실수

- 설정값을 코드에 하드코딩한다.
  ```java
  return new ApiClient("https://prod.example.com", "secret");
  ```
- `@Bean` method를 직접 호출해 새 객체 생성과 Bean 조회를 혼동한다.
  ```java
  new AppConfig().clock();
  ```
- 하나의 Configuration에 모든 설정을 몰아넣는다.
  ```java
  class AppConfig { dataSource(); kafka(); security(); redis(); }
  ```

## 체크 질문

1. `@Configuration`과 `@Bean`은 각각 어떤 역할을 하는가?
2. `proxyBeanMethods=false`를 사용할 때 주의해야 할 점은 무엇인가?
3. `@ConfigurationProperties`가 `@Value` 여러 개보다 나을 수 있는 이유는 무엇인가?
4. 외부 secret을 설정 클래스에 하드코딩하면 어떤 운영 위험이 있는가?

## 요약

Configuration은 Java 코드로 Bean 정의를 구성하는 방식이다. 외부 라이브러리 객체와 infrastructure Bean을 등록하고, 설정값은 externalized configuration으로 분리한다. 백엔드에서는 관심사별 설정 분리, secret 관리, 테스트 대체 가능성을 함께 고려한다.

## 참고 출처

- [Spring Framework Reference - Java-based Container Configuration](https://docs.spring.io/spring-framework/reference/core/beans/java.html): `@Configuration`과 `@Bean` 기반 설정을 반영했다.
- [Spring Boot Reference - Externalized Configuration](https://docs.spring.io/spring-boot/reference/features/external-config.html): 외부 설정과 property source 순서를 반영했다.
- [Spring Boot Reference - Configuration Properties](https://docs.spring.io/spring-boot/reference/features/external-config.html#features.external-config.typesafe-configuration-properties): 타입 안전 설정 바인딩을 반영했다.

## 자체 검수

이 유닛은 Configuration, Bean method, proxyBeanMethods, externalized configuration, ConfigurationProperties처럼 설정 클래스 전용 개념으로 구성했다. 예시도 Clock Bean 등록과 테스트 교체라 DI 일반 유닛과 구별된다.
