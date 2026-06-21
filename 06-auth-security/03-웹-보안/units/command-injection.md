# Command Injection

## 학습 목표

Command Injection이 사용자 입력이 OS 명령의 일부로 해석되어 서버에서 임의 명령이 실행되는 취약점임을 이해한다. Shell metacharacter, argument separation, allowlist, ProcessBuilder, sandboxing, least privilege를 설명할 수 있어야 한다.

## 핵심 개념

Command Injection은 애플리케이션이 사용자 입력을 shell command 문자열에 붙일 때 발생한다. 파일 변환, 이미지 처리, 압축, ping, git, ffmpeg 같은 외부 명령 호출이 위험 지점이다. 입력에 `;`, `&&`, `|`, `$()`, backtick이 들어가면 추가 명령이 실행될 수 있다.

Shell을 거치지 않는 argument separation이 중요하다. 문자열 하나를 shell에 넘기지 말고, executable과 argument 배열을 분리한다. Java에서는 `ProcessBuilder(List<String>)`가 shell parsing을 피하는 데 도움이 된다.

Allowlist validation은 실행 가능한 명령과 옵션을 제한한다. 사용자가 입력한 파일명, 형식, 옵션을 그대로 넘기지 않고 허용 확장자와 정해진 옵션만 사용한다. 특히 출력 경로는 workspace 밖으로 나가지 않도록 canonical path를 확인한다.

Least privilege와 sandboxing은 피해를 줄인다. 외부 명령은 낮은 권한 사용자, 제한된 디렉터리, container sandbox, seccomp/AppArmor 같은 제약 안에서 실행한다. command injection이 발생해도 전체 서버 권한을 얻지 못하게 한다.

## 동작 원리

취약한 코드는 `"convert " + filename + " out.png"`처럼 문자열 명령을 만든 뒤 shell에 넘긴다. Shell은 metacharacter를 해석하고, 공격자의 입력이 두 번째 명령이나 redirection으로 실행된다. argument 배열을 사용하면 입력은 하나의 argument로 전달되어 shell control operator로 해석되지 않는다.

명령 실행 결과와 에러 처리도 중요하다. timeout 없이 외부 명령을 실행하면 요청 thread가 오래 묶인다. stdout/stderr를 읽지 않으면 프로세스가 block될 수 있다. 업로드 파일 처리에서는 파일 크기와 실행 시간을 제한한다.

## 백엔드 실무 연결

이미지 썸네일 생성 API가 `convert {uploadedPath} {outputPath}`를 shell 문자열로 실행하면 파일명에 `; curl attacker`가 들어갈 때 위험하다. 파일명은 서버가 생성한 UUID로 바꾸고, ImageMagick 같은 라이브러리는 보안 정책과 취약점 업데이트를 관리한다.

OWASP Command Injection 문서와 OS Command Injection Defense Cheat Sheet는 shell 호출 회피, parameterization, allowlist validation, 최소 권한을 강조한다. CWE-78도 OS command injection을 별도 취약점으로 정의한다. 이 내용을 반영해 외부 명령 호출 코드는 보안 리뷰 대상에 올린다.

## 예시

취약한 코드:

```java
Runtime.getRuntime().exec("sh -c 'convert " + fileName + " out.png'");
```

방어 코드:

```java
ProcessBuilder pb = new ProcessBuilder(
        "convert",
        inputPath.toString(),
        outputPath.toString()
);
pb.directory(workDir.toFile());
Process process = pb.start();
```

## 흔한 실수

1. Shell 문자열을 만든다.

```java
"ffmpeg -i " + userFile + " " + output
```

metacharacter가 해석된다. argument 배열로 분리한다.

2. 파일명 validation 없이 경로로 사용한다.

```java
Path input = Path.of(uploadDir, request.fileName());
```

path traversal과 command injection이 엮일 수 있다. 서버 생성 파일명과 canonical path 검사를 사용한다.

3. Timeout 없이 외부 명령을 실행한다.

악성 파일이나 큰 입력으로 프로세스가 오래 실행된다. process timeout과 kill 정책을 둔다.

4. 웹 서버 권한으로 모든 명령을 실행한다.

침해 시 피해가 크다. 낮은 권한 사용자와 sandbox를 사용한다.

## 체크 질문

- Shell metacharacter가 command injection을 만드는 원리는 무엇인가?
- `ProcessBuilder` argument 배열이 문자열 shell 실행보다 안전한 이유는 무엇인가?
- 파일 변환 기능에서 command injection 외에 어떤 경로 검증이 필요한가?
- 외부 명령 실행에 timeout과 낮은 권한이 필요한 이유는 무엇인가?

## 요약

Command Injection은 사용자 입력이 OS 명령으로 해석될 때 발생한다. Shell 문자열을 피하고 argument 배열, allowlist validation, 안전한 경로 처리, timeout, sandbox, 최소 권한을 함께 적용해야 한다.

## 참고 출처

- https://owasp.org/www-community/attacks/Command_Injection : command injection 공격 개념과 예시를 반영했다.
- https://cheatsheetseries.owasp.org/cheatsheets/OS_Command_Injection_Defense_Cheat_Sheet.html : shell 회피, argument separation, allowlist 방어를 반영했다.
- https://cwe.mitre.org/data/definitions/78.html : CWE-78 OS Command Injection 정의와 영향 범위를 반영했다.

## 자체 검수

이 유닛은 shell metacharacter, OS command, ProcessBuilder, argument separation, sandboxing처럼 Command Injection에 특화했다. 예시와 실수도 `Runtime.exec`, 파일 변환 명령, timeout 없는 프로세스 실행을 다뤄 SQL Injection과 다르다.
