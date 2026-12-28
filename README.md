# AWS 3-1 실습 기록

이 저장소는 AWS EC2, IAM, CloudTrail 실습의 실행 기록과 정리 결과를 보관합니다.

## 계정별 실제 수행 범위

### 기존 계정: `594069950341`

- 리전: 시드니(`ap-southeast-2`)
- EC2 인스턴스 생성, SSH 접속, Nginx 응답 확인
- AI API 호출 테스트
- CloudTrail에서 `RunInstances`와 `TerminateInstances` 확인
- 인스턴스, 키페어, 보안 그룹 등 실습 자원 정리 완료

### 새 계정: `161987605390`

- 리전: 서울(`ap-northeast-2`)
- IAM 사용자 `practice_user` 생성
- 다음 관리형 정책 연결
  - `AmazonEC2FullAccess`
  - `AWSCloudShellFullAccess`
  - `AWSCloudTrail_ReadOnlyAccess`
- `practice_user`로 콘솔 로그인 및 최초 비밀번호 변경 완료
- 조직 SCP의 서울 리전 제한을 관리 계정에서 확인하고 `ap-northeast-2` 허용 목록에 추가함
- CloudShell을 서울 리전에서 정상 실행
- 기본 VPC에서 EC2 생성, SSH 접속, Nginx 설치 및 외부 `HTTP 200` 확인
- CloudTrail 이벤트 기록에서 `RunInstances`, `StopInstances`, `StartInstances` 확인
- 중지 전후 퍼블릭 IP 변경 보너스 과제 확인

CloudShell 오류의 원인은 다음 정책에서 확인되었고, 서울 리전을 허용하도록 수정했습니다.

```text
arn:aws:organizations::085293014868:policy/o-hzuy8iefpn/service_control
```

새 계정과 기존 계정의 실행 결과는 서로 다른 계정의 사실로 구분해 기록합니다.

## 문서

- [실행 기록](docs/run-log.md)
- [새 계정 3-1 상세 실행 가이드](docs/3-1-new-account-complete-guide.md)
- [초보자용 AWS·컴퓨터 용어집](docs/beginner-glossary.md)
- [정리 체크리스트](docs/cleanup-checklist.md)
- [오류 및 조치 기록](docs/troubleshooting.md)

민감 정보(비밀번호, API 키, 프라이빗 키)는 저장소에 포함하지 않습니다.
