# SSRF

## 학습 목표

SSRF(Server-Side Request Forgery)가 서버가 공격자가 지정한 URL로 내부/외부 요청을 보내게 되는 취약점임을 이해한다. Internal metadata endpoint, allowlist, DNS rebinding, private IP 차단, redirect 제한, egress policy를 설명할 수 있어야 한다.

## 핵심 개념

SSRF는 서버가 사용자 입력 URL을 가져오는 기능에서 발생한다. 이미지 URL 업로드, 웹훅 테스트, URL preview, PDF 변환, callback URL 검증 같은 기능이 위험하다. 공격자는 서버를 프록시처럼 사용해 내부망 리소스에 접근하려 한다.

Metadata endpoint는 클라우드 환경에서 치명적이다. AWS EC2의 instance metadata service 같은 내부 주소에 접근하면 credential이 노출될 수 있다. 최신 환경은 IMDSv2 같은 보호를 제공하지만, 애플리케이션 SSRF 방어가 여전히 필요하다.

Allowlist는 가장 강한 방어다. 임의 URL을 허용하지 않고, 호출 가능한 host와 scheme을 제한한다. webhook 대상이 고객 도메인처럼 넓어야 한다면 private IP, localhost, link-local, metadata IP, internal domain을 차단하고 DNS rebinding을 고려한다.

Redirect 제한도 중요하다. 처음 URL은 외부 host였지만 302로 내부 IP에 redirect될 수 있다. 모든 redirect hop마다 scheme, host, resolved IP를 다시 검증해야 한다.

## 동작 원리

취약한 서버는 `url` parameter를 받아 HTTP client로 그대로 요청한다. 공격자는 `http://169.254.169.254/latest/meta-data/` 또는 `http://localhost:8080/admin`을 넣어 서버 내부에서 접근하게 만든다. 응답이 사용자에게 반환되면 데이터 유출이 되고, 반환되지 않아도 blind SSRF로 내부 port scan이 가능하다.

DNS rebinding은 처음 검증 때는 public IP였던 domain이 실제 요청 때 private IP로 바뀌는 기법이다. URL host 문자열만 검사하면 우회될 수 있으므로 DNS resolve 결과와 연결 대상 IP를 검증한다.

네트워크 계층 egress policy는 보조 방어다. 애플리케이션 서버가 metadata endpoint나 내부 관리망으로 나가는 연결 자체를 막으면 SSRF 성공 가능성을 줄인다.

## 백엔드 실무 연결

프로필 이미지 URL을 서버가 다운로드해 저장하는 기능이 있다고 하자. 사용자가 `http://localhost:8080/actuator/env`를 넣으면 서버가 자기 자신에게 요청할 수 있다. 다운로드 서비스는 `https`만 허용하고, DNS resolve 후 private range를 차단하며, redirect hop도 검증해야 한다.

OWASP SSRF Prevention Cheat Sheet는 allowlist, URL 파싱 주의, DNS/IP 검증, redirect 제한, network layer 방어를 설명한다. AWS는 metadata service 보호와 IMDSv2 사용을 권장한다. 이 내용을 반영해 클라우드 서버 egress rule에서 metadata IP 접근도 제한한다.

## 예시

취약한 코드:

```java
String body = restTemplate.getForObject(request.url(), String.class);
```

방어 방향:

```java
URI uri = URI.create(request.url());
if (!uri.getScheme().equals("https")) throw new BadRequestException("https only");
if (!allowedHosts.contains(uri.getHost())) throw new BadRequestException("host not allowed");
```

## 흔한 실수

1. URL host 문자열만 검사한다.

```java
if (!url.contains("localhost")) allow();
```

IP literal, DNS rebinding, encoded host로 우회될 수 있다. 파싱과 DNS/IP 검증을 수행한다.

2. Redirect 후 목적지를 검증하지 않는다.

외부 URL이 내부 URL로 redirect될 수 있다. hop마다 검증한다.

3. Private IP range를 차단하지 않는다.

`127.0.0.1`, `10.0.0.0/8`, `169.254.0.0/16` 접근이 가능해진다. private/link-local range를 차단한다.

4. 서버 egress를 완전히 열어둔다.

애플리케이션 방어가 뚫리면 내부망 전체로 요청할 수 있다. outbound network policy를 둔다.

## 체크 질문

- SSRF가 클라우드 metadata endpoint와 만나면 왜 위험한가?
- URL allowlist가 blocklist보다 안전한 이유는 무엇인가?
- Redirect hop마다 검증해야 하는 이유는 무엇인가?
- DNS rebinding은 단순 host 검사에 어떤 우회를 만드는가?

## 요약

SSRF는 서버가 공격자 지정 URL로 요청을 보내 내부 리소스나 cloud credential을 노출하는 취약점이다. allowlist, scheme/host/IP 검증, redirect 제한, private range 차단, egress policy를 함께 적용해야 한다.

## 참고 출처

- https://owasp.org/www-community/attacks/Server_Side_Request_Forgery : SSRF 공격 개념과 내부 요청 위험을 반영했다.
- https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html : allowlist, DNS/IP 검증, redirect 방어를 반영했다.
- https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html : cloud metadata service와 IMDSv2 보호 관점을 반영했다.

## 자체 검수

이 유닛은 SSRF, metadata endpoint, private IP 차단, DNS rebinding, redirect hop 검증, egress policy처럼 SSRF 전용 개념으로 작성했다. 예시와 실수도 URL preview/download 기능, localhost/metadata 접근, DNS 검증 문제에 집중되어 다른 injection 유닛과 구별된다.
