# 클라우드 자원 점검 및 정리 체크리스트

이 문서는 새 계정 `161987605390`의 서울 리전 3-1 실습에 사용한 자원과 정리 결과를 기록한다.
시드니 리전의 이전 실습 자원은 이 보고서에 포함하지 않는다.

## 작업 환경

| 항목 | 실제 값 |
|---|---|
| AWS 계정 | `161987605390` |
| 조직 관리 계정 | `085293014868` |
| 리전 | 서울 `ap-northeast-2` |
| VPC | `vpc-0ee5430fcae0981fa` |
| VPC CIDR | `172.31.0.0/16` |
| 인스턴스 유형 | `t3.micro` |
| 운영체제 | Amazon Linux 2023 |

## 자원 점검 표

| 자원 | 식별자 | 생성 시각 | 과금 시작 시점 | 정리 후 조회 결과 |
|---|---|---|---|---|
| EC2 인스턴스 | `i-018b46be2cf1f9a9f` | CloudTrail `RunInstances`: `2026-12-28T03:06:34+00:00` | 인스턴스가 실행된 시점. `t3.micro` 사용량과 EBS 사용량이 비용 기준이 될 수 있음 | 종료 요청 후 `wait instance-terminated` 성공 |
| 키 페어 | `practice-key-seoul` | 별도 생성 시각 출력 미기록 | 키 페어 자체에는 일반적인 EC2 사용 요금 없음 | AWS 등록 키 페어 삭제 성공, `Return: true` |
| EBS 루트 볼륨 | 인스턴스에 연결된 루트 볼륨. 별도 ID 출력 미기록 | 별도 생성 시각 출력 미기록 | 볼륨이 생성되어 저장 공간을 사용하는 동안 | `available` 볼륨 조회 결과 없음 |
| 보안 그룹 | `sg-0ec692fe736f64810` (`3-1-practice-sg`) | 별도 생성 시각 출력 미기록 | 보안 그룹 자체에는 일반적인 사용 요금 없음 | 삭제 성공, `Return: true` |
| 공인 IPv4 주소 | 최종 주소 `52.79.177.42` | IP 할당 시각 별도 미기록 | 인스턴스에 공인 IPv4가 연결되어 사용될 때의 AWS 요금 정책을 확인해야 함 | 인스턴스 종료로 더 이상 연결되지 않음 |

`생성 시각 별도 미기록`은 실제 실행 기록에 해당 API의 생성 시각이 출력되지 않았다는 뜻이다.
확인하지 않은 시각을 추정해 적지 않았다. EC2 생성 시각은 CloudTrail의 `RunInstances` 기록으로 확인했다.

## 보너스 과제 결과

| 항목 | 중지 전 | 중지 후 | 다시 시작 후 | 판단 |
|---|---|---|---|---|
| 인스턴스 상태 | `running` | `stopped` | `running` | 인스턴스 자체는 유지됨 |
| 프라이빗 IP | `172.31.4.63` | `172.31.4.63` | `172.31.4.63` | 유지됨 |
| 공인 IP | `13.125.101.34` | `None` | `52.79.177.42` | 중지 중 해제되고 재시작 때 새 주소 할당 |
| Nginx HTTP 응답 | `HTTP/1.1 200 OK` | 중지 중 확인 불가 | `HTTP/1.1 200 OK` | 재시작 뒤 서비스 정상 |

공인 IP가 바뀐 이유는 탄력적 IP를 연결하지 않고 자동 할당 공인 IPv4를 사용했기 때문이다.
서버를 오래 켜 두기 전에는 인스턴스 상태, EBS 볼륨, 공인 IPv4 요금, 보안 그룹의 외부 공개 범위를 먼저 확인해야 한다.

## CloudTrail 감사 기록

| 이벤트 | 시각 UTC | 사용자 표시 |
|---|---|---|
| `RunInstances` | `2026-12-28T03:06:34+00:00` | `f4e80458-40e1-706c-50ef-53d6a3cbce44` |
| `StopInstances` | `2026-12-28T03:09:56+00:00` | `f4e80458-40e1-706c-50ef-53d6a3cbce44` |
| `StartInstances` | `2026-12-28T03:12:32+00:00` | `f4e80458-40e1-706c-50ef-53d6a3cbce44` |
| `TerminateInstances` | 별도 조회 출력 미기록 | - |

`TerminateInstances`는 제공된 실행 캡처와 출력 원문에 별도 조회 결과가 없어 시각을 임의로 만들지 않았다.
과제 제출 전에는 다음 명령으로 종료 이벤트를 다시 조회해 결과를 이 표에 추가해야 한다.

```bash
aws cloudtrail lookup-events --region ap-northeast-2 --lookup-attributes AttributeKey=EventName,AttributeValue=TerminateInstances --max-results 5 --query 'Events[].{Time:EventTime,User:Username,Event:EventName}' --output table
```

## 최종 정리 명령과 결과

```bash
aws ec2 terminate-instances --region ap-northeast-2 --instance-ids i-018b46be2cf1f9a9f --query 'TerminatingInstances[0].CurrentState.Name' --output text
```

출력은 `shutting-down`이었다. 종료 요청이 접수된 상태라는 뜻이다.

```bash
aws ec2 wait instance-terminated --region ap-northeast-2 --instance-ids i-018b46be2cf1f9a9f
```

출력 없이 프롬프트가 돌아왔다. 인스턴스가 `terminated` 상태가 될 때까지 기다리는 명령이므로 출력이 없는 것이 정상이다.

```bash
aws ec2 delete-security-group --region ap-northeast-2 --group-id sg-0ec692fe736f64810
aws ec2 delete-key-pair --region ap-northeast-2 --key-name practice-key-seoul
rm practice-key-seoul.pem
test -e practice-key-seoul.pem && echo "파일이 남아 있습니다" || echo "파일이 삭제되었습니다"
aws ec2 describe-volumes --region ap-northeast-2 --filters Name=status,Values=available --query 'Volumes[].{VolumeId:VolumeId,Size:Size,State:State}' --output table
```

- 보안 그룹과 키 페어 삭제 결과는 모두 `Return: true`였다.
- 개인 키 확인 결과는 `파일이 삭제되었습니다`였다.
- `available` EBS 볼륨 조회는 데이터 행이 없었다.

따라서 EC2, 실습용 보안 그룹, AWS 키 페어, CloudShell 개인 키 파일을 정리했고 남은 미연결 EBS 볼륨도 확인되지 않았다.
