# Brute Force 방어

## 학습 목표

Brute Force 공격이 로그인, OTP, 비밀번호 재설정, 토큰 추측 같은 인증 경로에서 반복 시도로 credential을 맞히려는 공격임을 이해한다. Account lockout, throttling, exponential delay, MFA, credential stuffing 탐지, 안전한 실패 메시지를 설명할 수 있어야 한다.

## 핵심 개념

Brute force는 가능한 값을 반복해서 시도하는 공격이다. 비밀번호 로그인, 6자리 OTP, reset token, coupon code 같은 짧거나 예측 가능한 값이 대상이 된다. Credential stuffing은 다른 서비스에서 유출된 ID/PW 조합을 대량 시도하는 형태다.

Throttling은 실패 시도를 느리게 만든다. 계정, IP, device, ASN 단위로 실패 횟수를 집계하고 지연을 늘린다. Rate limiting은 전체 속도 제한이고, brute force 방어는 인증 실패 패턴과 계정 보호에 더 초점을 둔다.

Account lockout은 일정 실패 횟수 후 계정을 잠그는 방식이다. 효과적이지만 공격자가 피해자 계정을 잠그는 DoS가 될 수 있다. 점진 지연, CAPTCHA, MFA challenge, 위험 기반 인증과 조합한다.

실패 메시지는 사용자 enumeration을 막아야 한다. “존재하지 않는 이메일”과 “비밀번호 틀림”을 구분해 보여주면 공격자가 가입 계정을 수집할 수 있다. 외부 메시지는 일반화하고 내부 로그에는 상세를 남긴다.

## 동작 원리

로그인 요청이 실패하면 서버는 계정 identifier, IP, user agent, device fingerprint를 기준으로 실패 카운터를 증가시킨다. 임계값을 넘으면 일정 시간 지연하거나 MFA/CAPTCHA를 요구하거나 임시 잠금을 적용한다.

성공 로그인도 위험 평가가 필요하다. 평소와 다른 국가, 새 device, 다수 실패 후 성공, 알려진 유출 비밀번호 사용은 추가 인증을 요구할 수 있다. Credential stuffing은 단일 계정보다 많은 계정에 낮은 빈도로 시도되므로 IP/ASN/API key 수준 집계가 필요하다.

OTP는 시도 횟수와 만료 시간이 특히 중요하다. 6자리 코드는 100만 가지뿐이므로 무제한 시도를 허용하면 언젠가 맞는다. OTP id별 attempt count를 저장하고 재발급 시 이전 코드를 폐기한다.

## 백엔드 실무 연결

로그인 API에 계정별 5회 실패 시 5분 지연, IP별 분당 제한, 의심 ASN 차단, 성공 후 실패 카운터 초기화를 적용할 수 있다. 단, 고객센터가 계정 잠금 해제를 처리할 수 있도록 audit log와 unlock 절차도 필요하다.

OWASP Authentication Cheat Sheet는 brute force 방어, account lockout, MFA, 안전한 오류 메시지를 다룬다. NIST SP 800-63B는 memorized secret 검증과 rate limiting 요구를 설명한다. 이 내용을 반영해 인증 endpoint에는 일반 API보다 더 촘촘한 남용 방어를 둔다.

## 예시

```java
if (loginAttemptService.isBlocked(username, ip)) {
    throw new TooManyRequestsException("try later");
}

boolean success = authenticationService.authenticate(username, password);
loginAttemptService.record(username, ip, success);
```

```http
HTTP/1.1 401 Unauthorized
Content-Type: application/json

{"code":"INVALID_CREDENTIALS","detail":"Invalid username or password"}
```

## 흔한 실수

1. 로그인 실패 횟수를 제한하지 않는다.

공격자가 무제한으로 비밀번호를 시도할 수 있다. 계정/IP/device 기준 throttling을 둔다.

2. 사용자 존재 여부를 메시지로 노출한다.

```json
{"error":"존재하지 않는 이메일입니다"}
```

계정 수집에 악용된다. 일반 실패 메시지를 사용한다.

3. OTP 시도 횟수를 제한하지 않는다.

짧은 숫자 코드는 brute force에 취약하다. OTP별 attempt count와 만료를 둔다.

4. Account lockout만 사용한다.

공격자가 피해자 계정을 계속 잠글 수 있다. 지연, MFA, 위험 기반 탐지와 조합한다.

## 체크 질문

- Brute force와 credential stuffing은 어떻게 다른가?
- 계정 잠금이 방어이면서 DoS 위험이 될 수 있는 이유는 무엇인가?
- 로그인 실패 메시지를 일반화해야 하는 이유는 무엇인가?
- OTP 인증에서 시도 횟수와 만료가 중요한 이유는 무엇인가?

## 요약

Brute force 방어는 인증 경로의 반복 시도를 늦추고 탐지하는 통제다. 계정/IP/device 기준 throttling, 안전한 실패 메시지, OTP attempt 제한, MFA, 위험 기반 탐지를 조합해야 한다.

## 참고 출처

- https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html : brute force 방어, account lockout, 오류 메시지 일반화 권고를 반영했다.
- https://pages.nist.gov/800-63-3/sp800-63b.html : 인증 시도 제한, memorized secret, 재인증 기준을 반영했다.
- https://owasp.org/www-community/attacks/Credential_stuffing : credential stuffing 공격 패턴과 방어 필요성을 반영했다.

## 자체 검수

이 유닛은 brute force, credential stuffing, account lockout, throttling, OTP attempt, 실패 메시지 일반화처럼 인증 반복 공격 방어에 특화했다. 예시와 실수도 로그인/OTP 실패 제한과 계정 잠금 DoS에 집중되어 Rate Limiting 일반 유닛과 다르다.
