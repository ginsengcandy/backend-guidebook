# Component Scan

## 학습 목표

- Component Scan이 classpath에서 stereotype annotation이 붙은 클래스를 Bean 후보로 찾는 과정임을 설명할 수 있다.
- `@Component`, `@Service`, `@Repository`, `@Controller`, base package를 이해한다.
- 백엔드에서 Bean 누락, 의도치 않은 Bean 등록, package 구조 문제를 진단할 수 있다.

## 핵심 개념

Component Scan은 Spring이 특정 package 아래 class를 훑어 Bean 후보를 자동 등록하는 기능이다. `@Component`와 그 특수화 annotation인 `@Service`, `@Repository`, `@Controller`가 대표 대상이다.

Spring Boot의 `@SpringBootApplication`은 `@ComponentScan`을 포함한다. 기본적으로 main application class가 있는 package와 하위 package를 scan한다. 그래서 main class 위치가 중요하다.

Stereotype annotation은 단순 Bean 등록뿐 아니라 의미도 드러낸다. `@Repository`는 persistence layer component임을 나타내며 exception translation과 연결될 수 있다.

## 동작 원리

컨테이너 시작 시 scanner는 base package의 class metadata를 읽고 include/exclude filter에 맞는 class를 BeanDefinition으로 등록한다. 이후 DI 단계에서 이 Bean들이 후보가 된다.

Scan 범위 밖의 class는 annotation이 있어도 Bean이 되지 않는다. 반대로 scan 범위가 너무 넓으면 테스트 fixture, 실험용 component, 다른 module class가 의도치 않게 Bean이 될 수 있다.

Bean 이름 충돌이나 같은 타입 후보 중복은 주입 실패를 만든다. Package 구조와 naming, qualifier/primary 정책이 필요하다.

## 백엔드 실무 연결

`com.example.app` 아래 main class를 두고 controller/service/repository를 하위 package에 두면 자동 scan이 자연스럽다. main class를 `com.example.app.boot` 아래에 두고 실제 component가 sibling package에 있으면 scan에서 빠질 수 있다.

멀티모듈 프로젝트에서는 공통 module의 component를 자동 scan할지 명시적으로 import할지 정해야 한다. 무분별한 scan은 module boundary를 흐린다.

테스트에서 slice test를 쓸 때 component scan 범위가 달라진다. `@WebMvcTest`는 controller 관련 Bean만 로드하므로 service Bean이 없을 수 있다.

## 예시

```java
@SpringBootApplication
public class BackendApplication {
}

@Service
class OrderService {
}
```

`BackendApplication`이 `com.example` package에 있고 `OrderService`가 `com.example.order` 아래에 있으면 기본 scan 대상이 된다.

## 흔한 실수

- main class를 하위 package에 둬 component가 scan되지 않는다.
  ```text
  com.example.boot.App
  com.example.order.OrderService
  ```
- `@Service`를 붙였는데 테스트 slice에서 로드될 거라 생각한다.
  ```java
  @WebMvcTest(OrderController.class)
  ```
- 너무 넓은 scan으로 원치 않는 Bean을 등록한다.
  ```java
  @ComponentScan("com")
  ```

## 체크 질문

1. `@SpringBootApplication`의 기본 component scan 범위는 어떻게 정해지는가?
2. `@Component`, `@Service`, `@Repository`는 어떤 관계인가?
3. Scan 범위가 너무 좁거나 너무 넓으면 각각 어떤 문제가 생기는가?
4. Slice test에서 Bean 누락이 발생하는 이유는 무엇인가?

## 요약

Component Scan은 stereotype annotation이 붙은 클래스를 Bean 후보로 자동 등록한다. Boot 기본 scan은 main class package 하위 기준이므로 package 구조가 중요하다. 백엔드에서는 module boundary, test slice, Bean 중복/누락을 component scan 범위와 함께 진단해야 한다.

## 참고 출처

- [Spring Framework Reference - Classpath Scanning](https://docs.spring.io/spring-framework/reference/core/beans/classpath-scanning.html): component scan과 stereotype annotation 설명을 반영했다.
- [Spring Boot Reference - Using the @SpringBootApplication Annotation](https://docs.spring.io/spring-boot/reference/using/using-the-springbootapplication-annotation.html): Boot 기본 component scan 범위를 반영했다.
- [Spring Framework Reference - Stereotype Annotations](https://docs.spring.io/spring-framework/reference/core/beans/classpath-scanning.html#beans-stereotype-annotations): `@Component` 특수화 annotation 의미를 반영했다.

## 자체 검수

이 유닛은 component scan, base package, stereotype annotation, scan filter, slice test처럼 Component Scan 전용 개념으로 구성했다. 예시도 main package 위치와 Bean 누락 문제라 ApplicationContext 일반 설명과 구별된다.
