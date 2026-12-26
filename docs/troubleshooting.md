# 오류 및 조치 기록

## 1. IAM 사용자 콘솔 로그인 생성 거부

### 오류 메시지

```text
AccessDenied when calling the CreateLoginProfile operation:
User: arn:aws:sts::594069950341:assumed-role/AccountFullAccessRole/...
is not authorized to perform: iam:CreateLoginProfile on resource: user practice_user
with an explicit deny in a service control policy
```

### 원인

현재 AWS New Project 계정의 AWS Organizations SCP가 `iam:CreateLoginProfile`을 명시적으로 거부했다.

### 조치

IAM 사용자와 필요한 정책은 생성했지만 콘솔 로그인 비밀번호를 만들지 못했다. IAM 사용자 콘솔 로그인은 제외하고 현재 프로젝트 역할로 EC2 실습을 진행한다.

## 2. CloudShell 환경 생성 실패

### 오류 내용

CloudShell 환경을 생성할 수 없으며 권한 부족 또는 VPC 환경 부재일 수 있다는 안내가 표시되었다.

### 조치

VPC 환경을 새로 만들지 않았다. 실습 자원 범위를 불필요하게 확장하지 않기 위해 로컬 PowerShell과 EC2 콘솔을 사용한다.

## 3. IAM 로그인 프로필 비밀번호 입력 오류

### 오류 메시지

```text
ValidationError when calling the CreateLoginProfile operation:
The specified value for password is invalid. It must contain only printable ASCII characters.
```

### 원인

비밀번호 입력 프롬프트에 셸 프롬프트와 로그인 URL이 함께 입력되었다.

### 조치

비밀번호를 영문·숫자·특수문자로만 다시 입력했지만, 이후 SCP 명시적 거부로 최종 생성에 실패했다.

## 4. Windows 키 파일 권한 오류

### 오류 메시지

```text
Load key ".\\practice-key.pem": Permission denied
Permission denied (publickey).
```

이후:

```text
WARNING: UNPROTECTED PRIVATE KEY FILE!
Permissions for '.\\practice-key.pem' are too open.
```

### 원인

키 파일에 현재 사용자 외의 권한 항목이 남아 있었다.

### 조치

다음 명령으로 상속을 제거하고 현재 사용자에게 읽기 권한만 부여한 뒤, 남아 있던 SID 권한을 제거했다.

```powershell
icacls .\practice-key.pem /inheritance:r
icacls .\practice-key.pem /grant:r "${env:USERNAME}:R"
icacls .\practice-key.pem /remove:g "*S-1-5-21-2066084401-72358471-349717972"
```

최종 확인 결과:

```text
.\practice-key.pem PLATINUM\PLATINUM:(R)
```

이후 SSH 접속에 성공했다.

## 5. 현재 미완료 작업

- [x] Nginx 설치
- [x] HTTP 200 응답 확인
- [x] AI API 호출 및 응답 원문 기록
- [ ] CloudTrail `RunInstances` 확인
- [ ] 자원 정리
- [ ] 정리 후 자원 재조회
- [ ] CloudTrail `TerminateInstances` 확인
