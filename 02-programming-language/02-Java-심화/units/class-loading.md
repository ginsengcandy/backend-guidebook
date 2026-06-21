# 클래스 로딩

## 학습 목표

- loading, linking, verification, preparation, resolution, initialization 단계를 설명할 수 있다.
- bootstrap, platform, application class loader와 delegation model을 이해한다.
- 백엔드에서 `ClassNotFoundException`, `NoClassDefFoundError`, dependency conflict를 진단할 수 있다.

## 핵심 개념

클래스 로딩은 JVM이 `.class` 파일을 찾아 메모리에 올리고 사용할 준비를 하는 과정이다. Java 코드는 모든 클래스를 시작 시 한 번에 로드하지 않고, 실행 중 필요해질 때 로드할 수 있다.

로딩은 binary class data를 찾는 단계다. 링킹은 검증, 준비, 해석으로 나뉜다. Verification은 bytecode가 JVM 규칙을 지키는지 확인하고, preparation은 static field 기본값을 준비하며, resolution은 symbolic reference를 실제 reference로 바꾼다. Initialization은 static initializer와 static field 초기화식을 실행한다.

Class loader 계층도 중요하다. Bootstrap class loader는 핵심 Java class를, platform class loader는 platform module을, application class loader는 classpath/module path의 애플리케이션 class를 로드한다. 일반적으로 parent delegation model을 사용해 부모 loader가 먼저 로드를 시도한다.

## 동작 원리

`new UserService()`를 실행하려면 JVM은 `UserService` class가 이미 로드되어 있는지 확인한다. 없으면 application class loader가 classpath에서 class file을 찾는다. 부모 delegation 때문에 먼저 상위 class loader가 같은 이름의 class를 찾을 기회를 가진다.

Static initialization은 한 번만 실행된다. `static final` 상수, static block, static field 초기화 순서는 class initialization 시점에 영향을 준다. static initializer에서 DB 연결이나 외부 API 호출처럼 실패 가능한 작업을 하면 class loading 시점 장애가 된다.

Class identity는 class name뿐 아니라 class loader까지 포함한다. 같은 class name과 bytecode라도 서로 다른 class loader가 로드하면 JVM에서는 다른 class로 취급될 수 있다. Application server, plugin, test runtime에서 이 문제가 나타난다.

## 백엔드 실무 연결

`ClassNotFoundException`은 class를 이름으로 로드하려 했지만 찾지 못한 checked exception이다. `NoClassDefFoundError`는 컴파일 시 있었던 class가 런타임에 없거나 초기화 실패 후 다시 접근할 때 나타날 수 있다. 둘은 비슷해 보여도 원인과 처리 계층이 다르다.

Spring Boot fat jar에서는 의존성 packaging이 중요하다. 로컬 IDE에서는 classpath에 있어서 동작하지만 빌드 산출물에 빠지면 운영에서 class loading 오류가 난다.

Dependency conflict는 같은 라이브러리의 여러 버전이 섞일 때 발생한다. 컴파일한 API와 런타임 API가 다르면 `NoSuchMethodError`처럼 class는 있는데 method가 없는 오류가 날 수 있다.

## 예시

```bash
java -verbose:class -jar app.jar
mvn dependency:tree
gradle dependencies --configuration runtimeClasspath
```

`-verbose:class`는 class가 어디서 로드되는지 확인할 때 유용하다. 의존성 트리는 버전 충돌과 누락을 찾는 출발점이다.

## 흔한 실수

- static initializer에 외부 자원 접근을 넣는다.
  ```java
  static final Config CONFIG = loadFromRemote(); // class 초기화 실패 위험
  ```
- 컴파일 classpath와 런타임 classpath 차이를 무시한다.
  ```text
  compileOnly dependency를 런타임에 필요로 하면 ClassNotFoundException이 난다.
  ```
- 같은 라이브러리 버전 충돌을 warning으로만 넘긴다.
  ```text
  NoSuchMethodError: com.fasterxml.jackson... // 런타임 버전 불일치 가능
  ```

## 체크 질문

1. Class loading의 linking 단계는 어떤 하위 단계로 나뉘는가?
2. Parent delegation model은 왜 핵심 Java class 보호에 도움이 되는가?
3. `ClassNotFoundException`과 `NoClassDefFoundError`는 어떻게 다른가?
4. 같은 class name이 class loader가 다르면 다른 타입이 될 수 있다는 말은 무엇인가?

## 요약

클래스 로딩은 class file을 찾아 JVM이 사용할 수 있게 만드는 과정이며 loading, linking, initialization 단계로 설명된다. Class loader 계층과 parent delegation은 어떤 class가 어느 위치에서 로드되는지 결정한다. 백엔드에서는 packaging, dependency conflict, static initialization 실패가 런타임 장애로 자주 드러난다.

## 참고 출처

- [JVM Specification SE 21 - Loading, Linking, and Initializing](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-5.html): 클래스 로딩 단계와 initialization 규칙을 반영했다.
- [Oracle Java 21 ClassLoader](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/ClassLoader.html): class loader delegation과 class loading API 설명을 반영했다.
- [Oracle Java 21 NoClassDefFoundError](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/NoClassDefFoundError.html): 런타임 class definition 누락 오류 설명을 반영했다.

## 자체 검수

이 유닛은 loading, linking, verification, preparation, resolution, initialization, class loader, delegation, classpath처럼 클래스 로딩 전용 용어로 구성했다. 흔한 실수도 static initializer와 dependency conflict라 JVM 구조 일반론과 구별된다.
