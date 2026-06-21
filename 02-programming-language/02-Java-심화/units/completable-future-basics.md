# CompletableFuture 기초

## 학습 목표

- `CompletableFuture`가 비동기 결과와 completion stage를 표현한다는 점을 설명할 수 있다.
- `supplyAsync`, `thenApply`, `thenCompose`, `thenCombine`, `exceptionally`, `handle`을 구분할 수 있다.
- 백엔드에서 외부 API 병렬 호출, timeout, 예외 전파, executor 지정 문제를 다룰 수 있다.

## 핵심 개념

`CompletableFuture<T>`는 나중에 완료될 값이나 실패를 표현한다. `Future`보다 풍부하게 callback chain을 구성할 수 있고, 여러 비동기 작업을 조합할 수 있다.

`thenApply`는 성공 결과를 동기적으로 변환한다. `thenCompose`는 변환 결과가 또 `CompletionStage`일 때 중첩 future를 펼친다. `thenCombine`은 독립적인 두 future 결과를 합친다. `exceptionally`와 `handle`은 예외를 처리한다.

`supplyAsync`는 supplier를 executor에서 실행한다. executor를 지정하지 않으면 common ForkJoinPool을 사용할 수 있다. 백엔드에서 blocking I/O를 common pool에 무심코 올리면 다른 작업에 영향을 줄 수 있으므로 명시적 executor가 안전하다.

## 동작 원리

CompletableFuture는 완료 상태를 가진다. 정상 완료, 예외 완료, 취소가 가능하다. 앞 stage가 완료되면 뒤 stage가 실행된다. `thenApplyAsync`처럼 Async가 붙은 메서드는 executor에서 다음 stage를 실행할 수 있다.

예외는 chain을 따라 전파된다. 중간 stage에서 예외가 나면 뒤의 성공 stage는 건너뛰고 예외 처리 stage가 실행된다. `join()`은 unchecked `CompletionException`을 던지고, `get()`은 checked `ExecutionException`을 던진다.

Java 9 이후 `orTimeout`, `completeOnTimeout` 같은 timeout API를 사용할 수 있다. 하지만 timeout은 future를 완료시키는 것이지, underlying blocking I/O가 항상 즉시 중단된다는 뜻은 아니다. HTTP client timeout과 executor 자원 관리를 함께 둬야 한다.

## 백엔드 실무 연결

사용자 프로필, 포인트, 쿠폰을 서로 독립적인 외부 API에서 가져온다면 `thenCombine`이나 `allOf`로 병렬화할 수 있다. 단, downstream이 버틸 수 있는 concurrency와 connection pool 제한을 넘으면 전체 장애가 된다.

예외 처리는 부분 실패 정책과 연결된다. 추천 API 실패는 빈 추천 목록으로 대체할 수 있지만, 결제 승인 실패는 숨기면 안 된다. `exceptionally`를 무조건 기본값으로 바꾸는 코드는 장애를 조용히 삼킨다.

Trace context와 MDC는 비동기 stage를 넘어 자동 전파되지 않을 수 있다. 로깅 correlation id가 끊기면 executor wrapping이나 context propagation 도구가 필요하다.

## 예시

```java
CompletableFuture<User> userFuture =
        CompletableFuture.supplyAsync(() -> userClient.fetch(userId), ioExecutor);

CompletableFuture<Point> pointFuture =
        CompletableFuture.supplyAsync(() -> pointClient.fetch(userId), ioExecutor);

CompletableFuture<UserPage> pageFuture = userFuture.thenCombine(pointFuture, UserPage::new)
        .orTimeout(2, TimeUnit.SECONDS);
```

두 외부 호출을 병렬로 시작하고 둘 다 성공하면 응답을 조립한다. timeout과 명시적 executor를 함께 둔다.

## 흔한 실수

- blocking I/O를 common pool에 올린다.
  ```java
  CompletableFuture.supplyAsync(() -> jdbc.query(...)); // executor 미지정
  ```
- `thenApply`와 `thenCompose`를 혼동해 future가 중첩된다.
  ```java
  CompletableFuture<CompletableFuture<User>> nested = f.thenApply(this::loadAsync);
  ```
- 예외를 기본값으로 모두 삼킨다.
  ```java
  future.exceptionally(e -> new PaymentResult("OK")); // 결제 실패 은폐
  ```

## 체크 질문

1. `thenApply`와 `thenCompose`는 어떤 반환 타입 차이를 다루는가?
2. Executor를 명시하지 않은 `supplyAsync`가 위험할 수 있는 이유는 무엇인가?
3. `orTimeout`이 underlying I/O 중단을 항상 보장하지 않는 이유는 무엇인가?
4. 부분 실패를 기본값으로 대체해도 되는 경우와 안 되는 경우는 어떻게 구분하는가?

## 요약

CompletableFuture는 비동기 결과와 stage 조합을 표현한다. 변환, 평탄화, 결합, 예외 처리, timeout을 선언적으로 구성할 수 있다. 백엔드에서는 명시적 executor, downstream concurrency, timeout, 예외 정책, context propagation을 함께 설계해야 한다.

## 참고 출처

- [Oracle Java 21 CompletableFuture](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CompletableFuture.html): completion stage 조합, async 실행, timeout API를 반영했다.
- [Oracle Java 21 CompletionStage](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CompletionStage.html): stage chaining과 exceptional completion 모델을 반영했다.
- [Oracle Java 21 ForkJoinPool](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ForkJoinPool.html): common pool 사용 배경과 blocking 작업 주의점을 반영했다.

## 자체 검수

이 유닛은 CompletableFuture, CompletionStage, thenApply, thenCompose, thenCombine, exceptionally, common pool, orTimeout처럼 CompletableFuture 전용 API로 구성했다. 흔한 실수도 common pool blocking과 future 중첩이라 ExecutorService 일반 유닛과 구분된다.
