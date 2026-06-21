# 예외 처리

## 학습 목표

- checked exception, unchecked exception, error의 차이를 설명할 수 있다.
- try/catch/finally, try-with-resources, exception wrapping, stack trace를 이해한다.
- 백엔드 API에서 예외를 HTTP 오류 응답, transaction rollback, logging 정책과 연결할 수 있다.

## 핵심 개념

예외는 정상 흐름으로 처리하기 어려운 상황을 호출자에게 알리는 메커니즘이다. Java의 `Throwable` 아래에는 `Exception`과 `Error`가 있고, `RuntimeException` 계열은 unchecked exception이다.

Checked exception은 method signature에 선언하거나 catch해야 한다. 파일 I/O, JDBC 같은 외부 자원 실패를 호출자에게 강제로 인식시킨다. Unchecked exception은 컴파일러가 처리를 강제하지 않으며, 잘못된 인자, 상태 위반, 프로그래밍 오류를 표현하는 데 자주 쓰인다.

Stack trace는 예외가 발생한 호출 경로를 보여준다. 장애 분석에서 원인 line과 호출 맥락을 찾는 핵심 자료다. 예외를 새로 던질 때 cause를 보존하지 않으면 원래 실패 위치를 잃는다.

## 동작 원리

예외가 throw되면 JVM은 현재 method에서 적절한 catch block을 찾고, 없으면 call stack을 거슬러 올라간다. matching catch가 발견되면 그 block이 실행되고, finally는 정상/예외와 관계없이 실행된다.

try-with-resources는 `AutoCloseable` 자원을 자동으로 닫는다. 파일, stream, JDBC connection처럼 반드시 닫아야 하는 자원에 적합하다. 예외가 발생해도 close가 호출되고, close 중 발생한 예외는 suppressed exception으로 보존될 수 있다.

예외 변환은 계층 경계에서 중요하다. Repository에서 발생한 SQL 예외를 service가 그대로 외부에 노출하기보다, 도메인 의미가 있는 예외나 공통 infrastructure 예외로 감싸는 방식이다. 단, 원인 cause는 유지해야 한다.

## 백엔드 실무 연결

Controller 밖으로 올라온 예외는 API 오류 응답으로 변환해야 한다. validation 실패는 400, 인증 실패는 401, 권한 부족은 403, 없는 resource는 404, 예상하지 못한 서버 오류는 500처럼 의미를 분리한다.

Transaction rollback은 예외 타입과 프레임워크 정책에 영향을 받는다. Spring은 기본적으로 unchecked exception에 rollback을 적용한다. checked exception을 던질 때 rollback 정책을 명시하지 않으면 의도와 다르게 commit될 수 있다.

로그는 한 번만, 충분한 맥락과 함께 남긴다. 같은 예외를 catch마다 계속 error로 찍으면 하나의 실패가 수십 줄의 중복 alert가 된다. correlation id, user id, resource id를 함께 남기되 token/password는 제외한다.

## 예시

```java
class OrderNotFoundException extends RuntimeException {
    OrderNotFoundException(long orderId) {
        super("order not found: " + orderId);
    }
}

Order findOrder(long id) {
    return repository.findById(id)
            .orElseThrow(() -> new OrderNotFoundException(id));
}
```

도메인 의미가 있는 예외를 던지면 API exception handler에서 404 응답으로 변환하기 쉽다.

## 흔한 실수

- cause를 버리고 예외를 새로 던진다.
  ```java
  catch (SQLException e) {
      throw new RuntimeException("db failed"); // cause 손실
  }
  ```
- 모든 예외를 잡고 무시한다.
  ```java
  catch (Exception ignored) { }
  ```
- resource를 finally 없이 직접 닫는다.
  ```java
  InputStream in = file.getInputStream();
  return in.readAllBytes(); // close 누락
  ```

## 체크 질문

1. Checked exception과 unchecked exception은 컴파일러 처리 관점에서 어떻게 다른가?
2. 예외 wrapping에서 cause를 보존해야 하는 이유는 무엇인가?
3. try-with-resources가 file/socket/JDBC 자원에 유용한 이유는 무엇인가?
4. API exception handler는 예외를 HTTP status로 어떻게 매핑해야 하는가?

## 요약

예외 처리는 실패를 호출 흐름 밖으로 전달하는 Java 메커니즘이다. checked/unchecked 구분, stack trace, cause 보존, try-with-resources, 계층별 예외 변환이 중요하다. 백엔드에서는 예외가 HTTP 응답, transaction rollback, logging, alert 정책으로 이어진다.

## 참고 출처

- [Oracle Java Tutorial - Exceptions](https://docs.oracle.com/javase/tutorial/essential/exceptions/index.html): Java 예외 구조와 try/catch/finally 설명을 반영했다.
- [Oracle Java Tutorial - Try-with-resources](https://docs.oracle.com/javase/tutorial/essential/exceptions/tryResourceClose.html): AutoCloseable 자원 해제와 suppressed exception 설명을 반영했다.
- [Oracle Java 21 Throwable](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Throwable.html): cause, stack trace, suppressed exception API를 반영했다.

## 자체 검수

이 유닛은 checked exception, unchecked exception, stack trace, cause, try-with-resources, suppressed exception, rollback처럼 예외 처리 전용 개념으로 구성했다. 흔한 실수도 cause 손실, swallow, resource leak이라 다른 Java 문법 유닛과 구별된다.
