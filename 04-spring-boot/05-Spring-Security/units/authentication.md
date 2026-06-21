# Authentication

## 학습 목표

Spring Security의 `Authentication`이 인증 요청과 인증 결과를 모두 표현하는 핵심 객체임을 이해한다. principal, credentials, authorities, authenticated flag, `AuthenticationManager`, `AuthenticationProvider`, `UserDetailsService`가 인증 흐름에서 어떤 역할을 하는지 설명할 수 있어야 한다.

## 핵심 개념

`Authentication`은 Spring Security에서 현재 사용자의 인증 상태를 표현하는 인터페이스다. 인증 전에는 username/password 같은 credential을 담은 요청 객체가 되고, 인증 후에는 principal과 authorities를 담은 결과 객체가 된다. 공식 문서는 `Authentication`이 principal, credentials, authorities를 제공한다고 설명한다.

`AuthenticationManager`는 인증 요청을 처리하는 진입점이다. 일반적으로 `ProviderManager`가 여러 `AuthenticationProvider`를 순서대로 호출한다. 각 provider는 자신이 처리할 수 있는 token type인지 확인하고, 처리 가능하면 credential을 검증해 authenticated token을 반환한다.

`AuthenticationProvider`는 실제 인증 로직을 가진다. `DaoAuthenticationProvider`는 `UserDetailsService`로 사용자 정보를 조회하고 `PasswordEncoder`로 password를 검증한다. JWT provider는 token signature, expiration, issuer, audience를 검증해 principal을 구성할 수 있다.

Authorities는 인가에 사용되는 권한 목록이다. 인증이 성공해도 authorities가 비어 있으면 대부분의 보호 자원에 접근할 수 없다. 사용자 role, permission, scope를 어떤 authority 문자열로 매핑할지 일관된 규칙이 필요하다.

## 동작 원리

인증 필터는 request에서 credential을 추출해 unauthenticated `Authentication`을 만든다. 예를 들어 form login은 `UsernamePasswordAuthenticationToken`을, bearer token은 bearer token 전용 authentication token을 만들 수 있다. 이 객체의 `isAuthenticated()`는 false다.

`AuthenticationManager.authenticate`가 호출되면 provider chain이 실행된다. 적절한 provider가 user lookup, password check, account status check, token validation을 수행한다. 성공하면 credentials가 제거되거나 보호된 authenticated 객체가 반환되고, 실패하면 `AuthenticationException`이 발생한다.

성공한 authentication은 `SecurityContext`에 저장된다. 이후 authorization은 이 객체의 principal과 authorities를 기준으로 판단한다. 그래서 custom authentication을 만들 때 principal type과 authority mapping을 잘못 설계하면 method security나 controller argument resolver에서 예상과 다른 값이 보인다.

## 백엔드 실무 연결

서비스별 principal 설계가 중요하다. email을 principal로 둘 수도 있지만, email 변경이 가능하다면 내부 user id를 principal 식별자로 두고 email은 attribute로 두는 편이 안전하다. JWT subject도 변경되지 않는 user id 또는 account id로 잡는 것이 감사 로그와 권한 캐시에 유리하다.

Spring Security 문서는 `ProviderManager`가 여러 provider에 인증을 위임할 수 있다고 설명한다. 이 내용을 적용하면 같은 애플리케이션에서 관리자 password login, API key 인증, JWT 인증을 서로 다른 provider로 분리하되 최종 결과는 모두 `Authentication`으로 통일할 수 있다.

OWASP는 credential 저장과 검증에서 안전한 password hashing과 계정 상태 검사를 요구한다. `DaoAuthenticationProvider`를 사용할 때도 disabled, locked, expired 상태와 password hash algorithm migration을 함께 고려해야 한다.

## 예시

```java
public record LoginUser(Long id, String email, Set<String> roles) {
}

public class CustomAuthenticationToken extends AbstractAuthenticationToken {
    private final LoginUser principal;

    public CustomAuthenticationToken(LoginUser principal, Collection<? extends GrantedAuthority> authorities) {
        super(authorities);
        this.principal = principal;
        setAuthenticated(true);
    }

    @Override
    public Object getCredentials() {
        return "";
    }

    @Override
    public LoginUser getPrincipal() {
        return principal;
    }
}
```

## 흔한 실수

1. 인증 후 credentials를 계속 들고 다닌다.

```java
return new UsernamePasswordAuthenticationToken(user, rawPassword, authorities);
```

원문 비밀번호가 메모리와 로그에 노출될 수 있다. 인증 후 credentials는 제거하거나 빈 값으로 둔다.

2. principal에 변경 가능한 email만 저장한다.

```java
String principal = user.getEmail();
```

email 변경 후 감사 로그, token subject, 권한 캐시가 엇갈릴 수 있다. 안정적인 user id를 포함한다.

3. authorities prefix를 제각각 만든다.

```java
new SimpleGrantedAuthority("ADMIN");
```

`hasRole("ADMIN")`은 `ROLE_ADMIN`을 찾는다. role/scope/permission prefix 규칙을 문서화한다.

4. `setAuthenticated(true)`를 인증 전 token에 사용한다.

```java
var token = new UsernamePasswordAuthenticationToken(username, password, List.of());
```

authorities가 있는 생성자는 authenticated로 취급될 수 있다. 인증 요청 token과 인증 완료 token 생성을 구분한다.

## 체크 질문

- `Authentication`은 인증 전과 인증 후에 각각 어떤 정보를 담는가?
- `AuthenticationManager`와 `AuthenticationProvider`의 역할은 어떻게 다른가?
- Principal을 email 대신 user id 중심으로 설계하는 장점은 무엇인가?
- Authorities prefix 불일치가 인가 실패를 만드는 이유는 무엇인가?

## 요약

`Authentication`은 Spring Security 인증 흐름의 입력과 출력이며, principal, credentials, authorities를 담는다. 안전한 인증 설계는 provider별 검증 로직을 분리하고, 인증 후 credential 제거와 안정적인 principal/authority 매핑을 보장한다.

## 참고 출처

- https://docs.spring.io/spring-security/reference/servlet/authentication/architecture.html : `Authentication`, `AuthenticationManager`, `ProviderManager`, `AuthenticationProvider` 구조를 반영했다.
- https://docs.spring.io/spring-security/reference/servlet/authentication/passwords/dao-authentication-provider.html : `DaoAuthenticationProvider`, `UserDetailsService`, `PasswordEncoder` 검증 흐름을 반영했다.
- https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html : 비밀번호 해시 저장과 credential 보호 관점을 흔한 실수에 반영했다.

## 자체 검수

이 유닛은 `Authentication` 객체 구조, provider chain, principal/credentials/authorities, authenticated flag처럼 인증 객체 자체에 초점을 맞췄다. 예시와 실수도 custom token, credential 제거, principal id, authority prefix 문제를 다루므로 로그인 필터나 SecurityContext 문서와 구별된다.
