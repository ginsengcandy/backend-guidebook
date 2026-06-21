# Refresh Token

## 학습 목표

Refresh Token이 짧은 access token을 재발급하기 위한 장기 credential이라는 점을 이해한다. Rotation, reuse detection, token family, 저장소 해시, 만료 정책, 로그아웃/탈취 대응이 백엔드 인증 설계에 어떤 영향을 주는지 설명할 수 있어야 한다.

## 핵심 개념

Refresh Token은 access token이 만료된 뒤 새 access token을 발급받기 위해 사용하는 credential이다. Access token은 API 호출마다 쓰이므로 짧게 유지하고, refresh token은 재발급 endpoint에서만 사용한다. OAuth 2.0 보안 권고는 refresh token rotation과 재사용 탐지를 탈취 대응 수단으로 설명한다.

Rotation은 refresh token을 사용할 때마다 새 refresh token을 발급하고 이전 token을 무효화하는 방식이다. 탈취된 이전 token이 다시 사용되면 reuse로 판단하고 token family 전체를 폐기할 수 있다. 이 전략은 replay 공격 탐지에 유리하지만 저장소 상태 관리가 필요하다.

Refresh token은 서버 저장소에 원문으로 보관하지 않는 것이 안전하다. 비밀번호처럼 해시해서 저장하면 DB 유출 시 즉시 사용할 수 없다. 단, token 자체가 충분히 긴 random value여야 하며, 해시 비교와 만료/폐기 상태를 함께 관리한다.

Device/session 단위 관리도 중요하다. 사용자가 여러 기기에서 로그인할 수 있다면 refresh token을 사용자 하나에 하나만 두는 방식은 불편하다. device id, user agent, IP, issuedAt, lastUsedAt, revokedAt을 저장해 사용자가 특정 기기만 로그아웃할 수 있게 한다.

## 동작 원리

로그인 성공 시 서버는 짧은 access token과 긴 refresh token을 발급한다. 클라이언트는 access token으로 API를 호출하고, 만료되면 refresh endpoint에 refresh token을 보낸다. 서버는 저장소에서 token hash, 만료 시간, 폐기 여부, token family 상태를 검증한다.

검증이 성공하면 서버는 새 access token과 새 refresh token을 발급하고, 기존 refresh token record를 used/revoked 상태로 바꾼다. 이후 같은 refresh token이 다시 들어오면 탈취 또는 replay로 보고 해당 family를 모두 폐기하거나 사용자 재로그인을 요구한다.

로그아웃은 refresh token 폐기를 중심으로 처리한다. Stateless access token은 만료 전까지 살아 있을 수 있으므로, 민감 서비스는 access token blacklist나 짧은 만료 시간을 함께 사용한다. 일반적으로 refresh token을 폐기하면 장기 세션 연장은 막을 수 있다.

## 백엔드 실무 연결

모바일 앱은 사용자가 자주 로그인하지 않게 해야 하므로 refresh token이 필요하다. 하지만 refresh token이 탈취되면 장기간 계정 접근이 가능하므로 rotation과 reuse detection을 설계한다. 재사용이 탐지되면 해당 기기의 token family를 폐기하고 사용자에게 보안 알림을 보낼 수 있다.

OAuth 2.0 Security Best Current Practice는 public client에서 refresh token rotation 또는 sender-constrained token을 권고한다. 이 내용을 실무에 적용하면 SPA/모바일 앱에서는 고정 refresh token을 오래 쓰지 않고, 재발급마다 교체하면서 재사용 탐지 로그를 남긴다.

OWASP JWT Cheat Sheet는 token 저장 위치와 탈취 위험을 다룬다. 브라우저에서는 localStorage 저장이 XSS에 취약하고, cookie 저장은 CSRF 고려가 필요하므로 클라이언트 유형별 저장 전략을 함께 결정해야 한다.

## 예시

```sql
create table refresh_tokens (
    id bigint primary key,
    user_id bigint not null,
    token_hash varchar(255) not null unique,
    token_family varchar(64) not null,
    expires_at timestamp not null,
    used_at timestamp null,
    revoked_at timestamp null,
    created_at timestamp not null,
    last_used_at timestamp null
);
```

```java
@Transactional
public TokenPair rotate(String rawRefreshToken) {
    RefreshToken token = refreshTokenRepository.findByHash(hash(rawRefreshToken))
            .orElseThrow(InvalidTokenException::new);
    token.verifyUsable();
    token.markUsed();

    String newRefresh = secureRandomToken();
    refreshTokenRepository.save(token.next(hash(newRefresh)));
    return tokenIssuer.issuePair(token.userId(), newRefresh);
}
```

## 흔한 실수

1. refresh token을 DB에 원문 저장한다.

```sql
insert into refresh_tokens(token) values ('eyJhbGciOi...');
```

DB 유출 시 바로 재사용된다. 긴 random token을 발급하고 hash만 저장한다.

2. rotation 없이 같은 token을 계속 쓴다.

탈취된 refresh token이 만료 전까지 반복 사용될 수 있다. rotation과 reuse detection을 적용한다.

3. access token과 refresh token 만료를 둘 다 길게 둔다.

```yaml
access-token-ttl: 30d
refresh-token-ttl: 30d
```

access token 탈취 피해가 커진다. access token은 짧게, refresh token은 더 길게 두되 폐기 가능하게 관리한다.

4. 로그아웃에서 access token만 삭제한다.

클라이언트 저장소에서 access token을 지워도 서버 refresh token이 살아 있으면 재발급될 수 있다. 서버 저장소의 refresh token을 revoke한다.

## 체크 질문

- Refresh token rotation은 탈취 탐지에 어떻게 도움을 주는가?
- Refresh token을 원문 저장하지 않는 이유는 무엇인가?
- 로그아웃에서 refresh token 폐기가 중요한 이유는 무엇인가?
- Access token과 refresh token의 만료 시간을 다르게 잡는 이유는 무엇인가?

## 요약

Refresh Token은 access token 재발급을 위한 장기 credential이며, 서버 상태 관리가 필요하다. rotation, reuse detection, 해시 저장, device별 revoke, 짧은 access token 정책을 함께 설계해야 탈취 피해를 줄일 수 있다.

## 참고 출처

- https://datatracker.ietf.org/doc/html/draft-ietf-oauth-security-topics : OAuth 2.0 보안 권고의 refresh token rotation, reuse detection 개념을 반영했다.
- https://oauth.net/2/refresh-tokens/ : refresh token의 목적과 access token 재발급 흐름을 반영했다.
- https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_for_Java_Cheat_Sheet.html : token 탈취, 저장 위치, 만료 전략에 대한 보안 관점을 반영했다.

## 자체 검수

이 유닛은 refresh token rotation, reuse detection, token family, hash 저장, revoke, device session처럼 재발급 credential 관리에 특화했다. 예시와 실수도 refresh token 테이블, 원문 저장 금지, rotation 누락, 로그아웃 폐기에 집중되어 JWT access token 검증 문서와 다르다.
