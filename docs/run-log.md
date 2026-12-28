# 클라우드 인스턴스 및 AI API 실행 기록

이 문서는 AWS 계정 `161987605390`의 서울 리전(`ap-northeast-2`)에서 수행한 3-1 실행 기록이다.
시드니 리전의 이전 보고서는 삭제 대상이므로 이 문서에는 서울 리전 결과만 기록한다.

## 1. 실습용 계정과 리전 확인

AWS 콘솔에서 `auderyai-Team Identity Delegated Admin` 프로젝트의 새 계정에 로그인한 뒤 CloudShell을 서울 리전 탭으로 열었다.

```bash
aws sts get-caller-identity
```

```json
{
    "UserId": "AROASLNZW0WHFC6E25IJJ:f4e80458-40e1-706c-50ef-53d6a3cbce44",
    "Account": "161987605390",
    "Arn": "arn:aws:sts::161987605390:assumed-role/AccountFullAccessRole/f4e80458-40e1-706c-50ef-53d6a3cbce44"
}
```

`Account`는 새 계정 번호이고 `Arn`은 현재 프로젝트 역할 세션의 ARN이다. 이 출력은 작업 대상 계정과 역할을 확인하는 증거다.

## 2. 조직 SCP 오류와 조치

처음에는 서울 리전의 CloudShell과 EC2 API가 조직 SCP에 의해 차단되었다.

```text
AccessDenied ... explicit deny in a service control policy
arn:aws:organizations::085293014868:policy/o-hzuy8iefpn/service_control_policy/p-h5h1jq2z
```

관리 계정에서 `AdvancedModeRegionRestrictionSecurityControlPolicy`의 `RegionFloor` 허용 목록을 확인하고 `ap-northeast-2`를 추가했다. 이후 새 계정에 다시 로그인하자 서울 리전 CloudShell과 EC2 조회가 정상 동작했다.

## 3. VPC와 서브넷 확인

```bash
aws ec2 describe-vpcs --region ap-northeast-2 --query 'Vpcs[].{VpcId:VpcId,Default:IsDefault,Cidr:CidrBlock}' --output table
```

```text
VpcId                  Default  Cidr
vpc-0ee5430fcae0981fa   True     172.31.0.0/16
```

```bash
aws ec2 describe-subnets --region ap-northeast-2 --filters Name=vpc-id,Values=vpc-0ee5430fcae0981fa --query 'Subnets[].{SubnetId:SubnetId,AZ:AvailabilityZone,Cidr:CidrBlock,PublicIP:MapPublicIpOnLaunch}' --output table
```

조회된 서브넷 중 사용한 서브넷은 `subnet-06b64f44ae3afd3e99`이며 `PublicIP=True`였다. 퍼블릭 IP 자동 할당과 기본 VPC의 인터넷 경로를 이용하기 위해 이 서브넷을 선택했다.

## 4. AMI와 키 페어

```bash
aws ssm get-parameter --region ap-northeast-2 --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 --query 'Parameter.Value' --output text
```

```text
ami-0cf9372f49658108b
```

최신 Amazon Linux 2023 AMI ID를 AWS 관리 파라미터에서 조회했다.

```bash
aws ec2 describe-key-pairs --region ap-northeast-2 --query 'KeyPairs[].KeyName' --output table
aws ec2 create-key-pair --region ap-northeast-2 --key-name practice-key-seoul --query 'KeyMaterial' --output text > practice-key-seoul.pem
chmod 400 practice-key-seoul.pem
```

- 키 페어 이름: `practice-key-seoul`
- 개인 키 보관 위치: CloudShell의 현재 작업 디렉터리 `practice-key-seoul.pem`
- 생성 시각: 별도 생성 시각 출력은 기록하지 못했으므로 `해당 없음`
- `chmod 400`: 파일 소유자만 읽을 수 있도록 권한 제한

개인 키의 내용은 기록하지 않았다.

## 5. 보안 그룹과 SSH 출처

```bash
aws ec2 create-security-group --region ap-northeast-2 --group-name 3-1-practice-sg --description "3-1 practice security group" --vpc-id vpc-0ee5430fcae0981fa --query 'GroupId' --output text
```

```text
sg-0ec692fe736f64810
```

```bash
curl -s https://checkip.amazonaws.com
```

```text
43.203.146.76
```

```bash
GROUP_ID=$(aws ec2 describe-security-groups --region ap-northeast-2 --filters Name=group-name,Values=3-1-practice-sg --query 'SecurityGroups[0].GroupId' --output text); aws ec2 authorize-security-group-ingress --region ap-northeast-2 --group-id "$GROUP_ID" --protocol tcp --port 22 --cidr 43.203.146.76/32
aws ec2 authorize-security-group-ingress --region ap-northeast-2 --group-id "$GROUP_ID" --protocol tcp --port 80 --cidr 0.0.0.0/0
```

포트 22는 `/32`로 단일 주소만 허용했고, 포트 80은 외부 HTTP 확인을 위해 모든 IPv4에서 허용했다.

## 6. EC2 생성과 SSH 접속

```bash
SUBNET_ID=$(aws ec2 describe-subnets --region ap-northeast-2 --filters Name=vpc-id,Values=vpc-0ee5430fcae0981fa --query 'Subnets[0].SubnetId' --output text); aws ec2 run-instances --region ap-northeast-2 --image-id ami-0cf9372f49658108b --instance-type t3.micro --key-name practice-key-seoul --security-group-ids "$GROUP_ID" --subnet-id "$SUBNET_ID" --associate-public-ip-address --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=3-1-practice}]' --query 'Instances[0].InstanceId' --output text
```

```text
i-018b46be2cf1f9a9f
```

```bash
aws ec2 describe-instances --region ap-northeast-2 --instance-ids i-018b46be2cf1f9a9f --query 'Reservations[0].Instances[0].{State:State.Name,PublicIP:PublicIpAddress,PrivateIP:PrivateIpAddress,Subnet:SubnetId}' --output table
```

첫 실행 결과:

```text
PrivateIP    PublicIP       State    Subnet
172.31.4.63  13.125.101.34  running  subnet-06b64f44ae3afd3e99
```

## 7. Nginx 설치와 HTTP 응답

```bash
ssh -i practice-key-seoul.pem -o StrictHostKeyChecking=no ec2-user@13.125.101.34 'sudo dnf install -y nginx && sudo systemctl enable --now nginx && curl -I http://localhost'
```

```text
HTTP/1.1 200 OK
Server: nginx/1.30.8
```

```bash
curl -I http://13.125.101.34
```

```text
HTTP/1.1 200 OK
Server: nginx/1.30.8
```

내부와 외부 모두 `200 OK`를 확인했다. 이는 Nginx, 퍼블릭 IP, 인터넷 경로, 보안 그룹 포트 80이 정상 작동했음을 뜻한다.

## 8. 보너스 과제

```bash
aws ec2 stop-instances --region ap-northeast-2 --instance-ids i-018b46be2cf1f9a9f --query 'StoppingInstances[0].CurrentState.Name' --output text
aws ec2 wait instance-stopped --region ap-northeast-2 --instance-ids i-018b46be2cf1f9a9f
aws ec2 start-instances --region ap-northeast-2 --instance-ids i-018b46be2cf1f9a9f --query 'StartingInstances[0].CurrentState.Name' --output text
aws ec2 wait instance-running --region ap-northeast-2 --instance-ids i-018b46be2cf1f9a9f
```

중지 후에는 `stopped`, 퍼블릭 IP `None`, 프라이빗 IP `172.31.4.63`이었다. 다시 시작한 뒤에는 `running`, 프라이빗 IP `172.31.4.63`, 퍼블릭 IP `52.79.177.42`였다.

```bash
curl -I http://52.79.177.42
```

```text
HTTP/1.1 200 OK
Server: nginx/1.30.8
```

프라이빗 IP와 인스턴스·EBS는 남았고, 자동 할당 공인 IP는 중지 때 사라졌다가 재시작 때 새 주소로 바뀌었다.

## 9. CloudTrail 확인

```bash
aws cloudtrail describe-trails --region ap-northeast-2 --query 'trailList[].{Name:Name,HomeRegion:HomeRegion,LogFileValidation:LogFileValidationEnabled}' --output table
```

별도 트레일 목록은 비어 있었다. 기본 이벤트 기록에서 다음을 확인했다.

```bash
aws cloudtrail lookup-events --region ap-northeast-2 --lookup-attributes AttributeKey=EventName,AttributeValue=RunInstances --max-results 5 --query 'Events[].{Time:EventTime,User:Username,Event:EventName}' --output table
aws cloudtrail lookup-events --region ap-northeast-2 --lookup-attributes AttributeKey=EventName,AttributeValue=StopInstances --max-results 5 --query 'Events[].{Time:EventTime,User:Username,Event:EventName}' --output table
aws cloudtrail lookup-events --region ap-northeast-2 --lookup-attributes AttributeKey=EventName,AttributeValue=StartInstances --max-results 5 --query 'Events[].{Time:EventTime,User:Username,Event:EventName}' --output table
```

`RunInstances`는 `2026-12-28T03:06:34+00:00`, `StopInstances`는 `2026-12-28T03:09:56+00:00`, `StartInstances`는 `2026-12-28T03:12:32+00:00`에 기록되었다. 사용자 표시는 모두 `f4e80458-40e1-706c-50ef-53d6a3cbce44`였다.

## 10. AI API 호출 기록

새 계정 서울 리전 실습에서 AI API 호출을 실행했다는 출력 원문은 제공된 기록에 포함되어 있지 않다. 이전 시드니 리전 보고서의 API 호출 내용을 서울 실습 결과처럼 복사하지 않았다.

과제 제출 전에는 새 계정의 인스턴스 안에서 실제로 API를 호출한 뒤 선택한 서비스, 모델, 환경변수 이름, 응답 상태 코드, 응답 본문 원문, 사용 후 키 제거 결과를 이 절에 추가해야 한다. API 키 값은 이 파일에 직접 기록하지 않는다.

## 11. 정리

```bash
aws ec2 terminate-instances --region ap-northeast-2 --instance-ids i-018b46be2cf1f9a9f --query 'TerminatingInstances[0].CurrentState.Name' --output text
aws ec2 wait instance-terminated --region ap-northeast-2 --instance-ids i-018b46be2cf1f9a9f
aws ec2 delete-security-group --region ap-northeast-2 --group-id sg-0ec692fe736f64810
aws ec2 delete-key-pair --region ap-northeast-2 --key-name practice-key-seoul
rm practice-key-seoul.pem
test -e practice-key-seoul.pem && echo "파일이 남아 있습니다" || echo "파일이 삭제되었습니다"
aws ec2 describe-volumes --region ap-northeast-2 --filters Name=status,Values=available --query 'Volumes[].{VolumeId:VolumeId,Size:Size,State:State}' --output table
```

종료 요청은 `shutting-down`, 대기 명령은 출력 없이 성공, 보안 그룹과 키 페어는 `Return: true`, 개인 키 확인은 `파일이 삭제되었습니다`, 미연결 EBS 조회는 행 없음이었다.
