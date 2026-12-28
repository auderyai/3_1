# 3 2 웹 서비스 공개 작업 인수인계서

## 인수인계 목적

이 문서는 `3-2.md`의 요구사항을 실제 작업 순서로 바꾸어, 다음 작업자가 새 프로젝트에서 인터넷에 공개되는 웹 서비스를 구성하고 제출물을 완성할 수 있도록 안내한다.

3-2의 핵심은 EC2 한 대를 만드는 데 있지 않다. VPC, Public Subnet, Internet Gateway, Route Table, Security Group, IAM 권한을 함께 구성하여 외부 사용자의 HTTP 요청이 EC2의 웹 서버까지 도달하는 경로를 만들고, 그 결과를 증빙하는 것이 핵심이다.

## 3 2 과제의 최종 목표

서울 리전(`ap-northeast-2`)에서 다음 흐름을 완성한다.

```text
인터넷 사용자
  -> 퍼블릭 IPv4
  -> Internet Gateway
  -> Public Subnet의 Route Table
  -> Security Group의 HTTP 80 허용
  -> EC2 인스턴스
  -> Nginx 또는 웹 애플리케이션
  -> 200 OK 또는 고정 응답
```

외부 접속이 되려면 위 경로의 어느 한 부분도 빠지면 안 된다. EC2가 실행 중이어도 Public Subnet의 기본 경로가 없거나, Internet Gateway가 연결되지 않았거나, Security Group이 80번 포트를 막고 있으면 외부 사용자는 웹 서비스를 이용할 수 없다.

## 반드시 제출해야 하는 산출물

| 산출물 | 파일 또는 증빙 | 반드시 포함할 내용 |
|---|---|---|
| 아키텍처 다이어그램 | `docs/architecture.png` 또는 `docs/architecture.pdf` | VPC, Public Subnet, Internet Gateway, EC2, Security Group과 외부에서 서비스로 들어오는 흐름 |
| 외부 접속 증빙 | README 기록과 스크린샷 1장 이상 | 브라우저 방식 또는 `/health` 방식 중 하나, URL 또는 공인 IP, 정상 응답 |
| 트러블슈팅 보고서 | `docs/troubleshooting.md` 또는 `.pdf` | 최소 1건의 증상, 가설, 검증, 조치, 결과, 재발방지 |
| 자원 정리 체크리스트 | `docs/cleanup-checklist.md` | EC2, EBS, Elastic IP, Internet Gateway, VPC 등 삭제·해제 확인 |

## 새 프로젝트와 기존 3 1의 구분

AWS 로그인 화면에서 `New Project (5940-6995-0341)`가 보였지만, 이 값은 화면 표시용 프로젝트 식별자일 수 있다. 실제 AWS 계정 ID와 작업 역할은 새 프로젝트에 로그인한 뒤 명령으로 확인해야 한다.

3-1에서 사용한 자원 ID는 3-2에 재사용하지 않는다. 새 프로젝트에서 계정, 리전, VPC, 서브넷, 보안 그룹, 키 페어를 다시 확인한다.

| 3-1 자원 | 기존 값 | 3-2 원칙 |
|---|---|---|
| 계정 | `161987605390` | 새 프로젝트에서 다시 확인 |
| 리전 | `ap-northeast-2` | 과제 제약상 서울 리전으로 설정 |
| VPC | `vpc-0ee5430fcae0981fa` | 새 프로젝트에서 새로 조회 |
| 서브넷 | `subnet-06b64f44ae3afd3e99` | 3-2용 Public Subnet을 새로 확인 또는 생성 |
| 보안 그룹 | `sg-0ec692fe736f64810` | 3-2용 규칙으로 새로 구성 |
| EC2 | `i-018b46be2cf1f9a9f` | 3-1 인스턴스는 이미 종료됨 |
| 키 페어 | `practice-key-seoul` | 새 프로젝트에서 안전하게 생성 |

## 작업 시작 단계

### 1 새 프로젝트 로그인과 계정 확인

새 프로젝트에 로그인한 뒤 CloudShell에서 다음을 실행한다.

```bash
aws sts get-caller-identity
```

`Account`는 실제 AWS 계정 ID이고, `Arn`은 현재 사용자 또는 역할이다. 이 출력 화면을 3-2 첫 번째 증빙으로 저장한다.

### 2 서울 리전 고정

```bash
export AWS_REGION=ap-northeast-2
aws configure set region "$AWS_REGION"
```

첫 줄은 현재 셸에서 사용할 리전 변수를 만든다. 둘째 줄은 AWS CLI 기본 리전을 서울로 설정한다. 이후 명령에 `--region "$AWS_REGION"`를 붙이면 다른 리전에 실수로 자원을 만드는 일을 줄일 수 있다.

### 3 작업 전 기존 자원 점검

```bash
aws ec2 describe-vpcs --region "$AWS_REGION" --output table
aws ec2 describe-subnets --region "$AWS_REGION" --output table
aws ec2 describe-route-tables --region "$AWS_REGION" --output table
aws ec2 describe-internet-gateways --region "$AWS_REGION" --output table
aws ec2 describe-security-groups --region "$AWS_REGION" --output table
aws ec2 describe-instances --region "$AWS_REGION" --output table
aws ec2 describe-volumes --region "$AWS_REGION" --output table
```

이 조회는 새 프로젝트에 이미 자원이 있는지 확인한다. 기존 자원이 있으면 그대로 사용하기 전에 소유자, 목적, 과금 상태를 확인한다. 다른 사람이 만든 자원을 임의로 삭제하지 않는다.

## 네트워크 구성 요구사항

3-2 원문은 VPC 1개, Public Subnet 1개, Internet Gateway 연결, `0.0.0.0/0 -> Internet Gateway` 기본 경로를 요구한다.

- VPC는 AWS 안에서 사용하는 독립적인 가상 네트워크다.
- Public Subnet은 Internet Gateway로 나가는 기본 경로를 가진 서브넷이다.
- Internet Gateway는 VPC와 인터넷 사이에서 통신을 전달한다.
- Route Table은 목적지 주소에 따라 다음 통신 경로를 정한다.

다음 경로가 반드시 존재해야 한다.

```text
Destination: 0.0.0.0/0
Target: Internet Gateway
```

다음 네트워크 증거를 저장한다.

- VPC ID와 CIDR
- Subnet ID, CIDR, Availability Zone
- Internet Gateway ID와 VPC 연결 상태
- Route Table ID와 `0.0.0.0/0`의 대상 Internet Gateway
- EC2가 실제 Public Subnet에 배치되었는지 여부

## EC2와 웹 서버 요구사항

3-2는 프리티어 대상 micro급 인스턴스 1대와 8~10GiB 수준의 EBS를 권장한다. OS는 Ubuntu LTS 또는 Amazon Linux 계열 중 하나를 선택한다.

EC2를 만든 뒤 SSH로 접속한다.

```bash
ssh -i <키파일.pem> ec2-user@<퍼블릭IP>
```

Ubuntu를 선택했다면 접속 사용자 이름은 이미지에 따라 `ubuntu`일 수 있다. 접속 사용자 이름은 AMI 문서와 실제 오류 메시지로 확인한다.

인스턴스 내부에서는 다음을 실행한다.

```bash
curl -I http://localhost
```

`HTTP/1.1 200 OK`가 나오면 인스턴스 내부 웹 서버가 정상 응답하는 것이다. 이것만으로 외부 접속이 증명되는 것은 아니므로 외부 검증을 별도로 수행한다.

## Security Group과 IAM의 구분

Security Group은 EC2 네트워크 카드에 적용되는 가상 방화벽이다.

| 포트 | 용도 | 허용 출발지 |
|---:|---|---|
| 80 | HTTP 웹 서비스 | `0.0.0.0/0` |
| 22 | SSH 관리 접속 | 학습자의 개인 공인 IP `/32` 또는 지정 IP 대역 |

`0.0.0.0/0`에 대해 전체 포트 `0-65535`를 허용하는 규칙은 만들지 않는다.

IAM은 AWS API를 호출할 수 있는 사용자와 역할의 권한을 관리한다. Security Group이 네트워크 접근을 제한한다면 IAM은 누가 EC2, VPC, Security Group을 만들거나 변경할 수 있는지를 제한한다. `AdministratorAccess`는 부여하지 않고 과제에 필요한 EC2, VPC, Security Group의 생성·조회·태그·연결 범위로 제한한다.

## 외부 접속 검증 방법

다음 두 방식 중 하나를 선택한다.

### 방식 A 브라우저 접속

```text
http://<EC2의 공인 IP>
```

브라우저에 Nginx 기본 페이지나 직접 만든 고정 문구가 정상 표시되는 화면을 캡처한다. README에는 사용한 URL과 검증 시각을 기록한다.

### 방식 B health 요청

```bash
curl -i http://<EC2의 공인 IP>/health
```

응답에 `200 OK`와 `OK` 같은 고정 응답이 포함되어야 한다. 이 명령을 실행한 컴퓨터가 EC2 내부가 아니라 외부 네트워크인지 기록한다.

## 트러블슈팅 보고서 작성법

최소 1건은 다음 순서로 작성한다.

```text
증상: 외부 브라우저에서 접속되지 않음
가설: Security Group의 80번 포트가 열려 있지 않음
검증: describe-security-groups로 인바운드 규칙 확인
조치: HTTP 80 포트를 필요한 범위로 추가
결과: 외부에서 200 OK 확인
재발방지: 필요한 포트와 출발지만 표로 관리하고 전체 포트 공개 금지
```

가능한 원인은 Nginx 실행 여부, localhost 응답, 80번 Security Group 규칙, Public Subnet 배치, Route Table의 Internet Gateway 경로, Internet Gateway 연결, 현재 공인 IP 순서로 좁힌다.

## 보너스 과제

### HTTPS 적용

무료 서브도메인 또는 보유 도메인을 연결하고 Let's Encrypt 같은 인증서로 HTTPS를 구성한다. `https://` 접속 화면과 인증서 적용 결과를 기록한다.

### Docker 컨테이너 배포

EC2에 Docker를 설치하고 컨테이너로 웹 서비스를 실행한다. 다음 두 증빙이 필수다.

```bash
docker ps
curl -i http://localhost
```

`docker ps`에는 컨테이너가 `Up` 상태로 보여야 하고, 외부에서는 브라우저 또는 `/health` 요청으로 정상 응답을 확인한다. README에는 이미지명, 실행 명령, 포트 매핑을 적는다.

## 정리 순서와 과금 방지

증빙을 모두 저장한 뒤 다음 항목을 확인하고 정리한다.

1. EC2 인스턴스 종료 및 `terminated` 확인
2. EBS 루트 볼륨과 미사용 볼륨 삭제 확인
3. Elastic IP를 사용했다면 Release 확인
4. NAT Gateway를 만들었다면 삭제 확인
5. Load Balancer를 만들었다면 삭제 확인
6. Internet Gateway 분리 및 삭제
7. Route Table과 Subnet 삭제
8. VPC 삭제
9. Billing Dashboard에서 남은 과금 항목 확인

EC2를 종료해도 EBS 볼륨이 남아 있을 수 있으므로 다음 명령으로 `available` 볼륨을 확인한다.

```bash
aws ec2 describe-volumes --region "$AWS_REGION" --filters Name=status,Values=available --query 'Volumes[].{VolumeId:VolumeId,Size:Size,State:State}' --output table
```

출력 행이 없어야 미연결 볼륨이 없다는 뜻이다. 행이 있으면 Volume ID를 기록하고 삭제 여부를 확인한다.

## 최종 작업 기록 목록

- [ ] 새 프로젝트의 실제 AWS 계정 ID와 ARN
- [ ] 서울 리전 확인
- [ ] VPC ID와 CIDR
- [ ] Public Subnet ID와 CIDR
- [ ] Internet Gateway ID와 연결 상태
- [ ] Route Table ID와 기본 경로
- [ ] Security Group ID와 22·80번 인바운드 규칙
- [ ] IAM 사용자 또는 Role과 최소 권한 정책
- [ ] EC2 ID, AMI, 인스턴스 유형, EBS 크기
- [ ] SSH 접속 증빙
- [ ] `curl http://localhost` 200 응답 증빙
- [ ] 외부 접속 방식 A 또는 B와 증빙 화면
- [ ] 아키텍처 다이어그램
- [ ] 트러블슈팅 1건 이상
- [ ] CloudTrail 생성·변경·삭제 이벤트
- [ ] 정리 후 EC2, EBS, Elastic IP, Internet Gateway, VPC 확인

현재 단계에서 아직 확인하지 않은 값을 추정해서 채우지 않는다. 실제 AWS 명령 출력과 증빙 사진을 확보한 뒤 이 문서와 3-2 제출 문서에 기록한다.
