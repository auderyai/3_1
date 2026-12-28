# 3-1 새 계정 실습 상세 기록

이 문서는 새 계정 `161987605390`에서 수행한 3-1 실습과 보너스 과제를 단계별로 정리한 기록이다. 화면 캡처와 CloudShell 실행 결과를 기준으로 작성했으며, 비밀번호·API 키·개인 키의 실제 값은 기록하지 않는다.

초보자에게 용어를 설명할 때는 함께 작성한 [초보자용 AWS·컴퓨터 용어집](beginner-glossary.md)을 참고한다. 용어집에는 EC2, CloudShell, VPC, SSH, HTTP, 보안 그룹, CloudTrail 등의 뜻과 실습에서의 역할을 쉬운 비유로 설명했다.

## 0. 작업 대상과 최종 결과

| 항목 | 값 |
|---|---|
| AWS 계정 | `161987605390` |
| 조직 관리 계정 | `085293014868` |
| 로그인 역할 | `AccountFullAccessRole` |
| 작업 리전 | 서울 `ap-northeast-2` |
| VPC | `vpc-0ee5430fcae0981fa` (`172.31.0.0/16`, 기본 VPC) |
| 인스턴스 | `i-018b46be2cf1f9a9f` |
| 인스턴스 유형 | `t3.micro` |
| AMI | `ami-0cf9372f49658108b` (Amazon Linux 2023) |
| 키 페어 | `practice-key-seoul` |
| 보안 그룹 | `3-1-practice-sg` |
| 최종 프라이빗 IP | `172.31.4.63` |
| 중지 전 퍼블릭 IP | `13.125.101.34` |
| 재시작 후 퍼블릭 IP | `52.79.177.42` |

최종적으로 다음을 확인했다.

- CloudShell이 서울 리전에서 실행됨
- EC2 인스턴스가 생성되고 `running` 상태가 됨
- SSH 접속 및 Nginx 설치 성공
- 내부 `curl http://localhost` 결과 `HTTP/1.1 200 OK`
- 외부 `curl http://퍼블릭IP` 결과 `HTTP/1.1 200 OK`
- 중지 후 시작했을 때 퍼블릭 IP가 변경되고 프라이빗 IP는 유지됨
- CloudTrail 이벤트 기록에서 `RunInstances`, `StopInstances`, `StartInstances` 확인

## 1. 처음 발생한 문제: 조직 SCP의 서울 리전 차단

처음에는 `practice_user`와 관리자 역할 모두에서 EC2와 CloudShell이 거부되었다. IAM 정책을 추가해도 해결되지 않은 이유는 조직의 SCP가 IAM 권한보다 우선하여 요청을 차단했기 때문이다.

오류에 표시된 정책 ARN은 다음과 같았다.

```text
arn:aws:organizations::085293014868:policy/o-hzuy8iefpn/service_control_policy/p-h5h1jq2z
```

조직 관리 계정에서 `AdvancedModeRegionRestrictionSecurityControlPolicy`의 `RegionFloor` 조건을 확인했다.

```json
"aws:RequestedRegion": [
  "ap-southeast-2",
  "unspecified",
  "us-east-1",
  "us-west-2"
]
```

이 목록에 서울 리전 `ap-northeast-2`가 없으므로 서울 리전의 EC2와 CloudShell 요청이 거부되었다. 관리 계정에서 목록에 다음 값을 추가하고 정책을 저장했다.

```json
"ap-northeast-2"
```

정책 수정 뒤 새 계정으로 다시 로그인하자 CloudShell과 EC2가 정상 작동했다. 이 조치는 계정의 IAM 사용자 정책을 바꾼 것이 아니라, 조직 차원의 리전 제한을 수정한 것이다.

## 2. CloudShell 계정과 리전 확인

### 명령어

```bash
aws sts get-caller-identity
```

### 명령어의 의미

- `aws`: AWS CLI를 실행한다.
- `sts`: Security Token Service를 사용한다.
- `get-caller-identity`: 현재 명령을 실행하는 주체의 계정 ID, 사용자/역할 ID, ARN을 조회한다.
- 이 명령은 리소스를 만들거나 수정하지 않는 읽기 전용 확인 명령이다.

### 실제 결과의 핵심

```json
{
  "Account": "161987605390",
  "Arn": "arn:aws:sts::161987605390:assumed-role/AccountFullAccessRole/..."
}
```

`Account`는 현재 작업 계정이 새 계정임을 뜻한다. `Arn`에 `assumed-role/AccountFullAccessRole`이 표시되므로 IAM 사용자가 아니라 프로젝트가 제공한 역할 세션으로 작업 중임을 뜻한다.

## 3. EC2 권한이 회복되었는지 확인

```bash
aws ec2 describe-instances --region ap-northeast-2 --query 'Reservations[].Instances[].InstanceId' --output table
```

### 설명

- `ec2 describe-instances`: 해당 리전의 EC2 인스턴스 목록을 조회한다.
- `--region ap-northeast-2`: 서울 리전을 명시한다. 기본 리전에 의존하지 않도록 했다.
- `--query 'Reservations[].Instances[].InstanceId'`: 응답 JSON에서 인스턴스 ID만 추출한다.
- `--output table`: 결과를 표 형태로 표시한다.

처음 결과가 비어 있었지만 오류가 없었다. 이는 권한 거부가 아니라 서울 리전에 인스턴스가 아직 없다는 뜻이다.

## 4. 기본 VPC와 서브넷 확인

### VPC 조회

```bash
aws ec2 describe-vpcs --region ap-northeast-2 --query 'Vpcs[].{VpcId:VpcId,Default:IsDefault,Cidr:CidrBlock}' --output table
```

### 결과

| VpcId | Default | Cidr |
|---|---|---|
| `vpc-0ee5430fcae0981fa` | `True` | `172.31.0.0/16` |

`Default=True`는 AWS가 계정과 리전에 기본으로 제공한 VPC라는 뜻이다. 이번 3-1에서는 별도 VPC를 새로 만들지 않고 이 기본 VPC를 사용했다.

### 서브넷 조회

```bash
aws ec2 describe-subnets --region ap-northeast-2 --filters Name=vpc-id,Values=vpc-0ee5430fcae0981fa --query 'Subnets[].{SubnetId:SubnetId,AZ:AvailabilityZone,Cidr:CidrBlock,PublicIP:MapPublicIpOnLaunch}' --output table
```

### 결과의 의미

서울의 `ap-northeast-2a`, `2b`, `2c` 서브넷이 조회되었고 모두 `PublicIP=True`였다. 이는 해당 서브넷에 생성하는 인스턴스가 퍼블릭 IPv4를 자동으로 받을 수 있음을 뜻한다. 실제 인스턴스는 첫 번째 서브넷에 생성되었고 최종 서브넷은 `subnet-06b64f44ae3fd3e99`로 확인되었다.

## 5. AMI와 기존 보안 그룹 확인

### 기본 보안 그룹 조회

```bash
aws ec2 describe-security-groups --region ap-northeast-2 --filters Name=vpc-id,Values=vpc-0ee5430fcae0981fa Name=group-name,Values=default --query 'SecurityGroups[].{GroupId:GroupId,Name:GroupName}' --output table
```

기본 보안 그룹은 존재했지만, 기본 보안 그룹은 일반적으로 같은 보안 그룹에 속한 리소스 간 통신 중심이므로 SSH와 HTTP 실습용으로 별도 보안 그룹을 만들었다.

### Amazon Linux 2023 AMI 조회

```bash
aws ssm get-parameter --region ap-northeast-2 --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 --query 'Parameter.Value' --output text
```

- SSM Parameter Store의 AWS 관리 파라미터에서 최신 Amazon Linux 2023 x86_64 AMI ID를 가져온다.
- AMI ID를 직접 추측하거나 오래된 값을 입력하지 않기 위한 방법이다.
- 결과: `ami-0cf9372f49658108b`

## 6. 키 페어 생성

먼저 기존 키 페어를 확인했다.

```bash
aws ec2 describe-key-pairs --region ap-northeast-2 --query 'KeyPairs[].KeyName' --output table
```

결과가 비어 있어 서울 리전에 키 페어가 없었다.

### 키 페어 생성

```bash
aws ec2 create-key-pair --region ap-northeast-2 --key-name practice-key-seoul --query 'KeyMaterial' --output text > practice-key-seoul.pem
```

### 한 줄씩 설명

- `create-key-pair`: EC2 SSH 접속용 키 페어를 생성한다.
- `--key-name practice-key-seoul`: AWS에 등록될 공개 키의 이름이다.
- `--query 'KeyMaterial'`: 생성 결과 중 개인 키 내용만 선택한다.
- `--output text`: JSON 따옴표 없이 개인 키를 텍스트로 출력한다.
- `> practice-key-seoul.pem`: 화면에 출력하지 않고 CloudShell의 파일에 저장한다.

개인 키는 이 명령을 실행한 순간에만 반환되므로 파일로 저장해야 한다. 개인 키 내용을 채팅, README, GitHub에 복사하면 안 된다.

### 권한 제한

```bash
chmod 400 practice-key-seoul.pem
```

SSH는 개인 키 파일이 다른 사용자가 읽을 수 있으면 접속을 거부할 수 있다. `chmod 400`은 파일 소유자에게만 읽기 권한을 주고 나머지 권한을 제거한다. 출력이 없는 것이 정상이다.

## 7. 실습용 보안 그룹 생성과 규칙 설정

### 보안 그룹 생성

```bash
aws ec2 create-security-group --region ap-northeast-2 --group-name 3-1-practice-sg --description "3-1 practice security group" --vpc-id vpc-0ee5430fcae0981fa --query 'GroupId' --output text
```

이 명령은 기본 VPC 안에 `3-1-practice-sg`라는 별도 보안 그룹을 만든다. 반환된 실제 ID는 `sg-0ec692fe736f64810`이었다.

### 실제 ID를 이름으로 다시 조회

처음 화면 캡처에서 ID를 잘못 옮겨 적는 실수가 있었으므로 이름으로 다시 조회했다.

```bash
aws ec2 describe-security-groups --region ap-northeast-2 --filters Name=group-name,Values=3-1-practice-sg --query 'SecurityGroups[].GroupId' --output text
```

이 방법은 ID를 직접 오타 내지 않고 AWS가 반환한 값을 확인하는 방법이다.

### SSH 허용

```bash
GROUP_ID=$(aws ec2 describe-security-groups --region ap-northeast-2 --filters Name=group-name,Values=3-1-practice-sg --query 'SecurityGroups[0].GroupId' --output text); aws ec2 authorize-security-group-ingress --region ap-northeast-2 --group-id "$GROUP_ID" --protocol tcp --port 22 --cidr 43.203.146.76/32
```

- 첫 부분은 보안 그룹 ID를 `GROUP_ID` 셸 변수에 저장한다.
- `authorize-security-group-ingress`는 인바운드 규칙을 추가한다.
- `--protocol tcp --port 22`는 SSH만 허용한다.
- `--cidr 43.203.146.76/32`는 확인된 공인 IP 한 개만 허용한다.
- `/32`는 단일 IPv4 주소를 뜻한다.

### HTTP 허용

```bash
aws ec2 authorize-security-group-ingress --region ap-northeast-2 --group-id "$GROUP_ID" --protocol tcp --port 80 --cidr 0.0.0.0/0
```

포트 80은 웹사이트 외부 확인을 위해 모든 IPv4 주소에 허용했다. 반대로 SSH 22는 인터넷 전체에 열지 않고 본인 IP만 허용했다.

## 8. EC2 인스턴스 생성

```bash
SUBNET_ID=$(aws ec2 describe-subnets --region ap-northeast-2 --filters Name=vpc-id,Values=vpc-0ee5430fcae0981fa --query 'Subnets[0].SubnetId' --output text); aws ec2 run-instances --region ap-northeast-2 --image-id ami-0cf9372f49658108b --instance-type t3.micro --key-name practice-key-seoul --security-group-ids "$GROUP_ID" --subnet-id "$SUBNET_ID" --associate-public-ip-address --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=3-1-practice}]' --query 'Instances[0].InstanceId' --output text
```

### 명령어 구성

- `SUBNET_ID=$(...)`: 기본 VPC의 첫 번째 서브넷 ID를 조회해 변수에 저장한다.
- `run-instances`: EC2 인스턴스를 생성한다.
- `--image-id`: 운영체제 이미지로 Amazon Linux 2023 AMI를 사용한다.
- `--instance-type t3.micro`: 소형 실습 인스턴스를 사용한다.
- `--key-name`: SSH 로그인에 사용할 키 페어를 지정한다.
- `--security-group-ids`: SSH/HTTP 규칙을 넣은 보안 그룹을 지정한다.
- `--subnet-id`: 퍼블릭 IP 자동 할당 서브넷을 지정한다.
- `--associate-public-ip-address`: 퍼블릭 IPv4 자동 할당을 요청한다.
- `--tag-specifications`: 콘솔에서 식별하기 쉽도록 Name 태그를 지정한다.
- `--query ... InstanceId`: 전체 응답 대신 새 인스턴스 ID만 출력한다.

### 결과

```text
i-018b46be2cf1f9a9f
```

## 9. 실행 상태와 IP 확인

```bash
aws ec2 describe-instances --region ap-northeast-2 --instance-ids i-018b46be2cf1f9a9f --query 'Reservations[0].Instances[0].{State:State.Name,PublicIP:PublicIpAddress,PrivateIP:PrivateIpAddress,Subnet:SubnetId}' --output table
```

첫 실행 결과:

- `State`: `running` — 인스턴스가 실행 중이다.
- `PublicIP`: `13.125.101.34` — 외부에서 접속할 때 사용할 주소다.
- `PrivateIP`: `172.31.4.63` — VPC 내부에서 사용하는 주소다.
- `Subnet`: `subnet-06b64f44ae3fd3e99` — 인스턴스가 배치된 서브넷이다.

## 10. SSH 접속과 Nginx 설치

```bash
ssh -i practice-key-seoul.pem -o StrictHostKeyChecking=no ec2-user@13.125.101.34 'sudo dnf install -y nginx && sudo systemctl enable --now nginx && curl -I http://localhost'
```

### 설명

- `ssh`: 원격 EC2에 접속한다.
- `-i practice-key-seoul.pem`: 앞에서 만든 개인 키를 사용한다.
- `-o StrictHostKeyChecking=no`: 실습 환경에서 최초 호스트 확인 프롬프트를 생략한다.
- `ec2-user@...`: Amazon Linux의 기본 사용자로 접속한다.
- `sudo dnf install -y nginx`: 패키지 관리자로 Nginx를 설치한다. `-y`는 설치 확인에 자동 동의한다.
- `sudo systemctl enable --now nginx`: 부팅 때 자동 시작하도록 등록하고 지금 즉시 시작한다.
- `curl -I http://localhost`: 서버 내부에서 HTTP 헤더만 요청한다.

### 결과

```text
HTTP/1.1 200 OK
Server: nginx/1.30.8
```

`200 OK`는 Nginx 프로세스가 실행되고 기본 문서를 정상적으로 반환했다는 뜻이다.

## 11. 외부 접속 확인

```bash
curl -I http://13.125.101.34
```

CloudShell에서 실행했으며 다음을 확인했다.

```text
HTTP/1.1 200 OK
Server: nginx/1.30.8
```

내부 접속뿐 아니라 외부 접속도 성공했으므로 퍼블릭 IP, 인터넷 게이트웨이, 라우팅, 보안 그룹의 TCP 80 규칙이 함께 정상 작동한 것이다.

## 12. 보너스: 중지·시작에 따른 퍼블릭 IP 변화

### 중지

```bash
aws ec2 stop-instances --region ap-northeast-2 --instance-ids i-018b46be2cf1f9a9f --query 'StoppingInstances[0].CurrentState.Name' --output text
```

인스턴스의 컴퓨팅 실행을 멈춘다. 이어서 완료를 기다렸다.

```bash
aws ec2 wait instance-stopped --region ap-northeast-2 --instance-ids i-018b46be2cf1f9a9f
```

`wait` 명령은 상태가 `stopped`가 될 때까지 기다리므로 성공 시 출력이 없는 것이 정상이다.

중지 후 조회 결과:

- 상태: `stopped`
- 퍼블릭 IP: `None`
- 프라이빗 IP: `172.31.4.63`

자동 할당 퍼블릭 IPv4는 중지할 때 해제되지만, 프라이빗 IP는 서브넷의 ENI에 남아 유지된다.

### 시작

```bash
aws ec2 start-instances --region ap-northeast-2 --instance-ids i-018b46be2cf1f9a9f --query 'StartingInstances[0].CurrentState.Name' --output text
```

```bash
aws ec2 wait instance-running --region ap-northeast-2 --instance-ids i-018b46be2cf1f9a9f
```

다시 실행 상태가 된 뒤 IP를 조회했다.

```bash
aws ec2 describe-instances --region ap-northeast-2 --instance-ids i-018b46be2cf1f9a9f --query 'Reservations[0].Instances[0].{State:State.Name,PublicIP:PublicIpAddress,PrivateIP:PrivateIpAddress}' --output table
```

결과:

- 상태: `running`
- 프라이빗 IP: `172.31.4.63` — 유지됨
- 퍼블릭 IP: `52.79.177.42` — `13.125.101.34`에서 변경됨

이는 탄력적 IP를 연결하지 않은 인스턴스의 정상적인 동작이다.

### 재시작 후 웹 확인

```bash
curl -I http://52.79.177.42
```

결과는 다시 `HTTP/1.1 200 OK`, `Server: nginx/1.30.8`이었다. 따라서 퍼블릭 IP 변경 후에도 서비스가 정상 동작했다.

## 13. CloudTrail 이벤트 확인

먼저 계정에 별도로 만든 CloudTrail 트레일이 있는지 조회했다.

```bash
aws cloudtrail describe-trails --region ap-northeast-2 --query 'trailList[].{Name:Name,HomeRegion:HomeRegion,LogFileValidation:LogFileValidationEnabled}' --output table
```

`describe-trails`는 저장용 트레일 구성을 조회하는 명령이다. 결과 표가 비어 있었으므로 이 계정에는 별도 트레일이 없었다. 이것은 CloudTrail을 전혀 사용할 수 없다는 뜻은 아니다. AWS 콘솔과 CLI에서 최근 API 이벤트를 확인하는 기본 이벤트 기록은 사용할 수 있었고, 아래 `lookup-events` 명령으로 실제 작업 기록을 확인했다. `LogFileValidation`은 로그 파일 변조 검증 설정 여부를 보여 주는 항목이다.

### 이벤트 기록 조회 명령의 공통 구조

아래 세 명령은 `lookup-events` 뒤의 이벤트 이름만 다르고 구조는 같다.

- `lookup-events`: CloudTrail 이벤트 기록을 검색한다.
- `--lookup-attributes AttributeKey=EventName,AttributeValue=...`: 특정 API 작업 이름만 찾는다.
- `--max-results 5`: 최대 5건만 조회한다.
- `--query 'Events[].{Time:EventTime,User:Username,Event:EventName}'`: 시각, 사용자 표시, 이벤트 이름만 추출한다.
- `--output table`: 초보자가 행과 열로 결과를 읽을 수 있게 표시한다.

따라서 생성·중지·시작 작업이 실제로 수행되었고 누가 호출했는지 확인할 수 있다.

### 생성 이벤트

```bash
aws cloudtrail lookup-events --region ap-northeast-2 --lookup-attributes AttributeKey=EventName,AttributeValue=RunInstances --max-results 5 --query 'Events[].{Time:EventTime,User:Username,Event:EventName}' --output table
```

결과:

```text
RunInstances  2026-12-28T03:06:34+00:00  f4e80458-40e1-706c-50ef-53d6a3cbce44
```

### 중지 이벤트

```bash
aws cloudtrail lookup-events --region ap-northeast-2 --lookup-attributes AttributeKey=EventName,AttributeValue=StopInstances --max-results 5 --query 'Events[].{Time:EventTime,User:Username,Event:EventName}' --output table
```

결과:

```text
StopInstances  2026-12-28T03:09:56+00:00  f4e80458-40e1-706c-50ef-53d6a3cbce44
```

### 시작 이벤트

```bash
aws cloudtrail lookup-events --region ap-northeast-2 --lookup-attributes AttributeKey=EventName,AttributeValue=StartInstances --max-results 5 --query 'Events[].{Time:EventTime,User:Username,Event:EventName}' --output table
```

결과:

```text
StartInstances  2026-12-28T03:12:32+00:00  f4e80458-40e1-706c-50ef-53d6a3cbce44
```

### 출력 항목의 의미

- `Event`: 실제 AWS API 작업 이름이다.
- `Time`: CloudTrail이 기록한 이벤트 시각이다. 표시는 UTC 기준이다.
- `User`: 호출 주체의 세션 식별 정보다.
- 세 이벤트가 모두 보인다는 것은 생성·중지·시작 작업이 감사 기록에 남았다는 뜻이다.

## 14. 실습에서 사용한 명령어를 읽는 방법

이 문서의 명령어는 크게 네 종류로 나뉜다.

1. `aws ... describe`, `get`, `lookup` 명령은 AWS에 있는 상태를 읽는 조회 명령이다. 보통 리소스를 만들거나 삭제하지 않는다.
2. `aws ... create`, `run`, `authorize`, `start`, `stop`, `terminate`, `delete` 명령은 AWS 리소스 상태를 바꾸는 실행 명령이다. 실행 전에 리전, ID, 대상이 맞는지 확인해야 한다.
3. `ssh`, `curl`, `chmod`, `rm`, `test`는 CloudShell 또는 EC2 Linux에서 사용하는 일반 컴퓨터 명령이다. AWS CLI가 AWS 서비스를 조작한다면, 이 명령들은 파일·네트워크·원격 컴퓨터를 다룬다.
4. `--query`와 `--output`은 결과를 읽기 쉽게 만드는 출력 옵션이다. AWS가 반환한 큰 JSON 전체 대신 필요한 항목만 표나 한 줄로 표시한다.

명령어에서 `--region ap-northeast-2`를 반복한 이유는 모든 작업을 서울 리전에 고정하기 위해서다. AWS 리소스는 리전별로 분리되어 있으므로 리전을 생략하면 다른 리소스를 조회하거나 잘못된 리전에 만들 수 있다.

## 15. 실제로 실행한 명령어 전체 해설

### 현재 공인 IP 확인

```bash
curl -s https://checkip.amazonaws.com
```

`curl`은 인터넷 주소에 요청을 보내는 일반 명령어다. 이 주소는 요청을 보낸 컴퓨터의 공인 IPv4 주소만 반환한다. SSH 포트 22를 `43.203.146.76/32`로 제한하기 전에, 현재 사용 중인 공인 IP를 확인하려고 실행했다. `-s`는 진행 표시와 불필요한 메시지를 숨긴다. 출력된 `43.203.146.76`은 EC2의 주소가 아니라 CloudShell이 인터넷으로 나갈 때 보이는 사용자 측 주소다.

### EC2 인스턴스 생성 전 권한과 빈 상태 확인

```bash
aws ec2 describe-instances --region ap-northeast-2 --query 'Reservations[].Instances[].InstanceId' --output table
```

이 명령은 서울 리전에 이미 실행 중인 EC2가 있는지 확인하기 위해 사용했다. `describe-instances`는 인스턴스를 조회하고, `Reservations[].Instances[].InstanceId`는 응답에서 인스턴스 ID만 골라낸다. 표에 아무 행도 없고 오류도 없으면 권한은 정상이며 해당 시점에 인스턴스가 없다는 뜻이다. 오류가 발생하면 권한이나 SCP 문제일 수 있다.

### 보안 그룹 ID를 이름으로 확인하고 변수에 저장

```bash
GROUP_ID=$(aws ec2 describe-security-groups --region ap-northeast-2 --filters Name=group-name,Values=3-1-practice-sg --query 'SecurityGroups[0].GroupId' --output text)
```

`$(...)`는 괄호 안 명령의 출력을 가져오는 셸 문법이다. 이 명령은 사람이 기억하기 쉬운 이름 `3-1-practice-sg`로 AWS에 조회한 뒤 실제 ID `sg-0ec692fe736f64810`을 `GROUP_ID` 변수에 저장한다. 뒤의 명령에서 ID를 직접 반복 입력하지 않아도 되므로 오타를 줄인다. `--output text`는 ID만 한 줄로 반환하게 한다.

### 키 페어를 CloudShell에서 삭제

```bash
aws ec2 delete-key-pair --region ap-northeast-2 --key-name practice-key-seoul
```

이 명령은 AWS에 등록된 공개 키를 삭제한다. `Return: true`는 AWS 등록 키 페어 삭제가 성공했다는 뜻이다. 이 작업만으로 CloudShell에 저장된 `practice-key-seoul.pem` 파일까지 자동 삭제되지는 않으므로, 별도로 파일 삭제를 수행해야 한다.

### CloudShell 개인 키 파일 삭제와 확인

```bash
rm practice-key-seoul.pem
```

`rm`은 Linux 파일 삭제 명령이다. `chmod 400`으로 쓰기 권한을 없앴기 때문에 CloudShell이 `remove write-protected regular file ...?`라고 확인을 물을 수 있다. 그때 `y`를 입력하면 삭제가 진행된다. 개인 키는 더 이상 접속에 필요하지 않고, 보관을 계속하면 비밀 정보가 남으므로 실습 종료 후 삭제했다.

```bash
test -e practice-key-seoul.pem && echo "파일이 남아 있습니다" || echo "파일이 삭제되었습니다"
```

`test -e`는 지정한 파일이 존재하는지 검사한다. `&&` 뒤의 문장은 검사 성공 시 실행되고, `||` 뒤의 문장은 검사 실패 시 실행된다. 따라서 `파일이 삭제되었습니다`가 출력되면 CloudShell 파일 시스템에서 개인 키가 사라진 것이다.

### 미연결 EBS 볼륨 확인

```bash
aws ec2 describe-volumes --region ap-northeast-2 --filters Name=status,Values=available --query 'Volumes[].{VolumeId:VolumeId,Size:Size,State:State}' --output table
```

EC2를 종료한 뒤에도 별도로 남은 EBS 볼륨이 있는지 확인하기 위해 실행했다. `available`은 어떤 EC2에도 연결되지 않은 볼륨 상태다. 출력 표가 비어 있으면 미연결 볼륨이 없다는 뜻이며, 이번 결과도 비어 있었다. 만약 `VolumeId`, `Size`, `State`가 표시되면 해당 볼륨은 별도 과금 대상이 될 수 있으므로 ID를 확인한 뒤 신중하게 삭제해야 한다.

### 조회 결과가 비어 있을 때의 해석

AWS CLI에서 표의 데이터 행이 없다는 것과 명령이 실패했다는 것은 다르다. 오류 문구 없이 프롬프트가 돌아오면 조회 대상이 0개일 가능성이 크다. 반대로 `AccessDenied`, `InvalidInstanceID.NotFound`, `InvalidGroup.NotFound` 같은 오류가 출력되면 권한·ID·리전이 잘못되었는지 확인해야 한다. 이번 실습에서는 키 페어 목록이 비어 있었고 새 키 페어를 만들었으며, 종료 뒤 `available` EBS 볼륨 조회가 비어 있어 남은 미연결 볼륨이 없음을 확인했다.

## 16. 최종 정리 작업

보너스 과제와 CloudTrail 캡처를 저장한 뒤, 다음 명령으로 실제 정리를 수행했다. 정리 전에는 반드시 인스턴스 ID가 맞는지 확인해야 한다. 이번 대상은 `i-018b46be2cf1f9a9f`였다.

### 16.1 EC2 인스턴스 종료 요청

```bash
aws ec2 terminate-instances --region ap-northeast-2 --instance-ids i-018b46be2cf1f9a9f --query 'TerminatingInstances[0].CurrentState.Name' --output text
```

`terminate-instances`는 EC2를 영구 종료하는 명령이다. `stop-instances`와 달리 다시 시작할 수 없는 최종 정리 작업이므로 증빙을 모두 저장한 뒤 실행해야 한다. 출력 `shutting-down`은 종료 요청이 접수되어 종료 절차가 진행 중이라는 뜻이지, 아직 완전히 삭제되었다는 뜻은 아니다.

### 16.2 종료 완료 대기

```bash
aws ec2 wait instance-terminated --region ap-northeast-2 --instance-ids i-018b46be2cf1f9a9f
```

`wait`는 상태가 `terminated`가 될 때까지 AWS 상태를 반복 확인한다. 성공하면 별도 출력 없이 셸 프롬프트가 돌아오는 것이 정상이다. 이 명령이 끝나야 보안 그룹 삭제와 남은 볼륨 확인을 안전하게 진행할 수 있다.

### 16.3 보안 그룹 삭제

```bash
aws ec2 delete-security-group --region ap-northeast-2 --group-id sg-0ec692fe736f64810
```

EC2가 종료된 뒤 더 이상 사용하지 않는 실습용 보안 그룹을 삭제했다. 출력의 `Return: true`는 삭제 요청이 성공했다는 뜻이다. 인스턴스나 네트워크 인터페이스가 아직 연결되어 있으면 삭제가 실패할 수 있으므로 인스턴스 종료 완료 후 실행한다.

### 16.4 키 페어 삭제

```bash
aws ec2 delete-key-pair --region ap-northeast-2 --key-name practice-key-seoul
```

AWS에 저장된 키 페어 등록을 제거한다. AWS의 공개 키 등록과 CloudShell의 개인 키 파일은 서로 다른 대상이므로 둘 다 정리해야 한다.

### 16.5 CloudShell 개인 키 파일 삭제

```bash
rm practice-key-seoul.pem
```

삭제 확인 질문이 나오면 `y`와 Enter를 입력한다. 이후 `test -e ...` 확인 명령에서 `파일이 삭제되었습니다`가 출력되었으므로 개인 키 파일도 삭제 완료로 기록했다.

### 16.6 정리 후 EBS 확인

```bash
aws ec2 describe-volumes --region ap-northeast-2 --filters Name=status,Values=available --query 'Volumes[].{VolumeId:VolumeId,Size:Size,State:State}' --output table
```

출력 행이 없었다. 따라서 이번 인스턴스 종료 뒤 `available` 상태로 남은 미연결 EBS 볼륨은 확인되지 않았다. 기본 설정으로 인스턴스의 루트 볼륨은 인스턴스 종료 시 함께 삭제되도록 생성되었으며, 이 조회는 남은 볼륨이 없는지 확인하는 안전 점검이다.

### 16.7 실제 최종 결과

- EC2 `i-018b46be2cf1f9a9f`: `shutting-down` 요청 후 `wait instance-terminated` 성공
- 보안 그룹 `sg-0ec692fe736f64810`: 삭제 성공, `Return: true`
- 키 페어 `practice-key-seoul`: 삭제 성공, `Return: true`
- CloudShell `practice-key-seoul.pem`: `test` 결과 `파일이 삭제되었습니다`
- 미연결 EBS 볼륨: `describe-volumes` 결과 행 없음
- 따라서 3-1 실습에 사용한 생성 리소스와 개인 키 파일의 정리가 완료되었다.

인스턴스를 단순히 `stop`만 하면 EBS와 공인 IPv4 등 일부 리소스가 남을 수 있으므로, 실습이 완전히 끝난 뒤에는 `cleanup-checklist.md`에 따라 정리한다.

## 17. 보안상 기록하지 않은 내용

- Builder ID 비밀번호
- IAM 비밀번호
- EC2 개인 키 파일 내용
- API 키와 토큰
- 외부 서비스의 민감한 응답 값

이 문서에는 재현에 필요한 명령 구조와 결과만 기록한다.
