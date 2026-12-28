# 클라우드 자원 점검 및 정리 체크리스트

> 이 문서는 기존 계정의 정리 기록과 새 계정 3-1의 정리 기록을 구분해서 보관한다. 아래 `새 계정 3-1` 절이 이번 서울 리전 실습에 해당한다.

## 새 계정 3-1 정리 결과

| 항목 | 값 |
|---|---|
| AWS 계정 | `161987605390` |
| 리전 | 서울 `ap-northeast-2` |
| EC2 인스턴스 | `i-018b46be2cf1f9a9f` |
| 보안 그룹 | `sg-0ec692fe736f64810` |
| 키 페어 | `practice-key-seoul` |
| 개인 키 파일 | `practice-key-seoul.pem` |

### 실행한 정리 명령

```bash
aws ec2 terminate-instances --region ap-northeast-2 --instance-ids i-018b46be2cf1f9a9f --query 'TerminatingInstances[0].CurrentState.Name' --output text
aws ec2 wait instance-terminated --region ap-northeast-2 --instance-ids i-018b46be2cf1f9a9f
aws ec2 delete-security-group --region ap-northeast-2 --group-id sg-0ec692fe736f64810
aws ec2 delete-key-pair --region ap-northeast-2 --key-name practice-key-seoul
rm practice-key-seoul.pem
test -e practice-key-seoul.pem && echo "파일이 남아 있습니다" || echo "파일이 삭제되었습니다"
aws ec2 describe-volumes --region ap-northeast-2 --filters Name=status,Values=available --query 'Volumes[].{VolumeId:VolumeId,Size:Size,State:State}' --output table
```

### 새 계정 최종 확인

- [x] EC2 종료 요청 결과 `shutting-down` 확인
- [x] `wait instance-terminated` 성공
- [x] 보안 그룹 삭제 결과 `Return: true`
- [x] 키 페어 삭제 결과 `Return: true`
- [x] 개인 키 파일 확인 결과 `파일이 삭제되었습니다`
- [x] `available` 상태 EBS 볼륨 조회 결과 없음
- [x] CloudTrail에서 `RunInstances`, `StopInstances`, `StartInstances` 확인

## 실습 환경

| 항목 | 값 |
| --- | --- |
| 실제 리전 | `ap-southeast-2` (시드니) |
| 원래 요구 리전 | `ap-northeast-2` (서울) |
| 리전 변경 사유 | Free New Project 계정의 서울 리전 사용 제한 |
| IAM 사용자 | 생성은 했으나 콘솔 로그인은 SCP 제한으로 미완료 |

## 자원 목록

| 자원 | 식별자 | 생성 시각 | 과금 시작 시점 | 정리 후 조회 결과 |
| --- | --- | --- | --- | --- |
| EC2 인스턴스 | `i-066a8f9b18c03f532` | 2026-12-26 16:16:55 (UTC+09:00) | 인스턴스 실행 시점 | `종료됨(Terminated)` 확인 |
| 키페어 | `practice-key` | 2026-12-26 16:05 (UTC+09:00) | 해당 없음 | AWS 등록 삭제 완료 확인 |
| EBS 볼륨 | `vol-0597637e7eae206b8` | 2026-12-26 16:16 (UTC+09:00) | 볼륨이 존재하는 동안 | 목록에서 사라짐 — 자동 삭제 확인 |
| 보안 그룹 | `cloud-ai-sg` (`sg-0b7e101e544f06ece`) | 해당 없음 | 해당 없음 | 삭제 완료 확인 |
| 공인 IPv4 주소 | `3.24.177.153` | 해당 없음 | 사용 조건에 따라 확인 필요 | 미정 |

### EC2 세부 정보

```text
리전: ap-southeast-2
가용 영역: ap-southeast-2b
인스턴스 유형: t3.micro
프라이빗 IPv4: 172.31.32.55
공인 IPv4: 3.24.177.153
VPC: vpc-0601ee647047982d4
서브넷: subnet-06e6d7e8d3434d146
루트 볼륨: 8 GiB gp3
```

## 보너스 과제

상태: 수행하지 않음

인스턴스 중지·재시작 전후의 자원 변화와 공인 IPv4 변화는 아직 기록하지 않았다.

## CloudTrail 이벤트

상태: `RunInstances`와 `TerminateInstances` 확인 완료.

| 이벤트 | 시각 | 사용자 | 인스턴스 ID |
| --- | --- | --- | --- |
| `RunInstances` | 2026-12-26 16:16:55 (UTC+09:00) | 화면에는 `f4e80458-40e1-706...`로 일부 표시 | `i-066a8f9b18c03f532` |
| `TerminateInstances` | 2026-12-26 17:34:21 (UTC+09:00) | 화면에는 `f4e80458-40e1-706...`로 일부 표시 | `i-066a8f9b18c03f532` |

## 정리 실행 기록

상태: 주요 AWS 자원, 로컬 키 파일, CloudTrail 종료 이벤트 확인까지 완료.

- [x] EC2 인스턴스 종료 — `종료됨(Terminated)` 확인
- [x] 생성한 EBS 볼륨 삭제 또는 종료 상태 확인 — 목록에 없음, 자동 삭제 확인
- [x] `cloud-ai-sg` 삭제 — `sg-0b7e101e544f06ece` 삭제 완료 확인
- [x] `practice-key`의 AWS 등록 키페어 삭제 — 삭제 완료 확인
- [x] 로컬 `practice-key.pem` 삭제 — `Test-Path` 결과 `False`
- [x] 자원을 다시 조회 — 인스턴스 종료됨, EBS 볼륨 없음, 보안 그룹 삭제됨, 키페어 삭제됨
- [x] CloudTrail `TerminateInstances` 확인 — 2026-12-26 17:34:21 (UTC+09:00)
