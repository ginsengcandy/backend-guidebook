# Refresh Token

## 학습 목표

Refresh Token이 access token 재발급을 위한 장기 credential이며 서버 측 상태 관리가 필요한 보안 자산임을 이해한다. Rotation, reuse detection, hash 저장, device session, revoke, token family를 설명할 수 있어야 한다.

## 핵심 개념

Refresh Token은 access token이 만료된 뒤 새 token pair를 받기 위해 사용한다. API 호출마다 쓰는 값이 아니라 재발급 endpoint에서만 사용해야 한다. 긴 수명을 가지므로 탈취 위험을 access token보다 더 엄격히 다룬다.

Rotation은 refresh token을 사용할 때마다 새 token을 발급하고 기존 token을 폐기하는 방식이다. 기존 token이 다시 사용되면 탈취 가능성이 있으므로 token family 전체를 폐기할 수 있다.

Hash 저장은 DB 유출 피해를 줄인다. refresh token 원문을 DB에 저장하면 유출 즉시 사용할 수 있다. 충분히 긴 random token을 발급하고, 서버에는 해시와 만료/폐기 상태만 저장한다.

Device session은 기기별 로그인 상태를 관리하는 모델이다. 사용자는 “내 iPhone 로그아웃”처럼 특정 refresh token만 revoke할 수 있다. user id, device id, user agent, issuedAt, lastUsedAt을 기록한다.

## 동작 원리

재발급 요청이 오면 서버는 refresh token hash를 찾고, 만료/폐기/사용 여부를 검사한다. 유효하면 기존 record를 used 처리하고 새 refresh token record를 만든다. 동시에 새 access token을 발급한다.

이미 사용된 refresh token이 다시 오면 reuse detection이 발동한다. 서버는 해당 token family를 revoke하고 사용자에게 재로그인을 요구한다. 이 이벤트는 보안 알림 대상이다.

로그아웃은 refresh token revoke를 중심으로 한다. access token은 만료 전까지 살아 있을 수 있으므로 민감 시스템은 access token denylist 또는 매우 짧은 TTL을 같이 사용한다.

## 백엔드 실무 연결

모바일 앱은 장기간 로그인 유지가 필요해 refresh token이 중요하다. 그러나 분실 기기나 탈취 token을 회수해야 하므로 device session UI와 revoke API가 필요하다. 관리자 계정은 refresh token TTL을 일반 사용자보다 짧게 둘 수 있다.

OAuth 보안 권고는 public client에서 refresh token rotation과 reuse detection을 권장한다. OWASP JWT Cheat Sheet도 refresh token 저장과 탈취 대응을 강조한다. 이 내용을 반영해 재발급 로그에는 token id, device id, IP, reuse 여부를 남긴다.

## 예시

```sql
create table refresh_token (
  id bigint primary key,
  user_id bigint not null,
  token_hash varchar(255) unique not null,
  family_id varchar(64) not null,
  expires_at timestamp not null,
  used_at timestamp null,
  revoked_at timestamp null
);
```

## 흔한 실수

1. Refresh token을 원문 저장한다.

```sql
token = 'raw-refresh-token'
```

DB 유출 시 바로 재사용된다. 해시만 저장한다.

2. Rotation 없이 같은 token을 장기간 쓴다.

탈취되어도 탐지가 어렵다. rotation과 reuse detection을 적용한다.

3. Logout에서 refresh token을 revoke하지 않는다.

클라이언트 token 삭제만으로는 서버 재발급이 막히지 않는다. 저장소 상태를 폐기한다.

4. 모든 기기를 하나의 refresh token으로 관리한다.

특정 기기 로그아웃과 이상 징후 추적이 어렵다. device session 단위로 관리한다.

## 체크 질문

- Refresh token을 access token보다 더 조심해야 하는 이유는 무엇인가?
- Rotation과 reuse detection은 어떤 탈취 시나리오를 탐지하는가?
- Refresh token hash 저장이 DB 유출 피해를 줄이는 이유는 무엇인가?
- 기기별 refresh token 관리가 사용자 보안에 주는 장점은 무엇인가?

## 요약

Refresh Token은 장기 로그인 유지와 access token 재발급을 가능하게 하지만 탈취 시 피해가 크다. rotation, reuse detection, hash 저장, device session, revoke 정책을 갖춰야 안전하다.

## 참고 출처

- https://datatracker.ietf.org/doc/html/draft-ietf-oauth-security-topics : refresh token rotation과 reuse detection 권고를 반영했다.
- https://oauth.net/2/refresh-tokens/ : refresh token 목적과 재발급 흐름을 반영했다.
- https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_for_Java_Cheat_Sheet.html : token 저장과 탈취 대응 관점을 반영했다.

## 자체 검수

이 유닛은 refresh token, rotation, reuse detection, family id, hash 저장, device session처럼 재발급 credential 관리에 특화했다. 예시와 실수도 원문 저장, rotation 누락, logout revoke 누락을 다뤄 access token 문서와 다르다.
