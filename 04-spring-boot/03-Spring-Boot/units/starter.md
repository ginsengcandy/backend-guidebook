# Starter

## 학습 목표

- Starter가 특정 기능에 필요한 의존성을 묶어 제공하는 Boot dependency descriptor임을 설명할 수 있다.
- web, data-jpa, validation, actuator starter가 어떤 자동 설정을 유도하는지 이해한다.
- 백엔드에서 starter 추가가 classpath와 auto configuration에 미치는 영향을 판단할 수 있다.

## 핵심 개념

Spring Boot Starter는 특정 기능 개발에 필요한 의존성을 편리하게 모은 dependency다. `spring-boot-starter-web`은 Spring MVC, Jackson, embedded Tomcat 등을 포함한다.

Starter 자체가 런타임 기능을 모두 구현하는 것이 아니라 classpath에 관련 라이브러리를 올린다. Auto Configuration은 그 classpath를 보고 설정을 활성화한다.

Boot dependency management는 starter들이 호환되는 버전 조합을 제공한다. 직접 버전을 섞으면 dependency conflict가 생길 수 있다.

## 동작 원리

Build tool이 starter를 의존성으로 추가하면 transitive dependency가 함께 들어온다. 예를 들어 web starter는 servlet stack 관련 라이브러리를 포함한다.

Classpath에 특정 class가 생기면 Auto Configuration condition이 match된다. 따라서 starter 추가는 단순 의존성 추가를 넘어 Bean 구성 변화로 이어진다.

Starter는 기능 단위로 선택한다. 필요 없는 starter를 넣으면 attack surface, 부팅 시간, 자동 설정이 늘 수 있다.

## 백엔드 실무 연결

REST API 서버에는 web, validation, actuator가 흔하다. JPA를 쓰지 않는 서비스에 data-jpa starter를 넣으면 불필요한 DataSource/JPA 설정 문제를 만들 수 있다.

보안 starter 추가 후 기본 security filter chain이 생겨 endpoint 접근이 막힐 수 있다. 의도한 보안 설정을 명시해야 한다.

Actuator starter는 운영 endpoint를 제공한다. 노출 범위를 설정하지 않으면 민감 정보 노출 위험이 있다.

## 예시

```gradle
dependencies {
    implementation("org.springframework.boot:spring-boot-starter-web")
    implementation("org.springframework.boot:spring-boot-starter-validation")
    implementation("org.springframework.boot:spring-boot-starter-actuator")
}
```

각 starter는 관련 라이브러리와 자동 설정 조건을 classpath에 제공한다.

## 흔한 실수

- 필요 없는 starter를 습관적으로 추가한다.
  ```gradle
  implementation("spring-boot-starter-data-jpa")
  ```
- starter가 가져오는 transitive dependency를 확인하지 않는다.
  ```bash
  ./gradlew dependencies
  ```
- actuator starter 추가 후 endpoint 노출 설정을 방치한다.
  ```yaml
  management.endpoints.web.exposure.include: "*"
  ```

## 체크 질문

1. Starter는 라이브러리와 자동 설정 중 어느 쪽에 직접 영향을 주는가?
2. Web starter가 포함하는 대표 구성 요소는 무엇인가?
3. Security starter 추가가 endpoint 동작을 바꿀 수 있는 이유는 무엇인가?
4. Actuator endpoint 노출을 제한해야 하는 이유는 무엇인가?

## 요약

Starter는 기능별 의존성을 묶어 classpath를 구성하고, Auto Configuration이 이를 보고 설정을 적용한다. 편리하지만 불필요한 starter는 자동 설정과 보안 표면을 늘린다. 백엔드에서는 필요한 기능 단위로 starter를 선택하고 dependency tree를 확인해야 한다.

## 참고 출처

- [Spring Boot Reference - Starters](https://docs.spring.io/spring-boot/reference/using/build-systems.html#using.build-systems.starters): Starter의 목적과 naming을 반영했다.
- [Spring Boot Reference - Dependency Versions](https://docs.spring.io/spring-boot/appendix/dependency-versions/index.html): Boot managed dependency 버전 조합을 반영했다.
- [Spring Boot Reference - Actuator Endpoints](https://docs.spring.io/spring-boot/reference/actuator/endpoints.html): Actuator starter와 endpoint 노출 설정을 반영했다.

## 자체 검수

이 유닛은 starter, transitive dependency, classpath, dependency management, actuator endpoint처럼 Boot Starter 전용 개념으로 구성했다. 예시도 Gradle starter 의존성이라 Auto Configuration 유닛과 구별된다.
