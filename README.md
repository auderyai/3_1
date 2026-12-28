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
- 보너스 확인 후 EC2 인스턴스 종료 완료
- 인스턴스 종료 후 실습용 보안 그룹, 키 페어, CloudShell 개인 키 파일 정리 완료
- 미연결 상태(`available`)의 EBS 볼륨이 조회되지 않음을 확인

### 새 계정 3-1의 최종 정리 상태

새 계정 실습은 생성, 접속, 웹 서비스 확인, 중지·시작 보너스, CloudTrail 감사 확인,
정리까지 완료했다. 상세 가이드에는 실행한 모든 AWS CLI와 Linux 명령어를 한 줄씩
나누어 설명하고, 각 명령어가 필요한 이유와 출력 항목의 의미를 초보자도 이해할 수
있도록 기록했다.

정리한 리소스는 다음과 같다.

| 리소스 | 정리 결과 |
|---|---|
| EC2 `i-018b46be2cf1f9a9f` | `terminated` 확인 |
| 보안 그룹 `sg-0ec692fe736f64810` | 삭제 성공(`Return: true`) |
| 키 페어 `practice-key-seoul` | 삭제 성공(`Return: true`) |
| CloudShell 개인 키 `practice-key-seoul.pem` | 파일 삭제 확인 |
| 미연결 EBS 볼륨 | `available` 조회 결과 없음 |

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
- 실행한 명령어의 목적과 결과를 찾으려면 [새 계정 3-1 상세 실행 가이드](docs/3-1-new-account-complete-guide.md)의 `명령어별 상세 해설`과 `최종 정리` 절을 참고한다.

민감 정보(비밀번호, API 키, 프라이빗 키)는 저장소에 포함하지 않습니다.
