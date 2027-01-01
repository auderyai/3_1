# 클라우드 인스턴스 및 AI(Artificial Intelligence) API(Application Programming Interface) 실행 기록

이 문서는 AWS(Amazon Web Services) 계정 `161987605390`의 서울 리전(`ap-northeast-2`)에서 수행한 3-1 실행 기록이다.
시드니 리전의 이전 보고서는 삭제 대상이므로 이 문서에는 서울 리전 결과만 기록한다.

## 이 문서에 나오는 약어 설명

이 문서에 등장하는 약어를 정리했다. 클라우드를 처음 접하는 사용자도 이해할 수 있도록 쉽게 풀어 설명한다.

| 약어 | 원래 용어 | 쉬운 설명 |
|---|---|---|
| AI | Artificial Intelligence (인공지능) | 사람처럼 글을 읽고 쓰고 대화할 수 있도록 만든 컴퓨터 프로그램이다. 챗봇이나 번역기가 대표적인 예다. |
| AMI | Amazon Machine Image (아마존 머신 이미지) | EC2 가상 서버를 만들 때 사용하는 운영체제 복사본이다. 새 컴퓨터를 살 때 미리 설치된 Windows나 macOS와 같은 역할이다. AMI를 선택하면 그 운영체제가 깔린 서버가 만들어진다. |
| API | Application Programming Interface (응용 프로그램 인터페이스) | 프로그램끼리 정보를 주고받기 위한 약속된 창구다. 식당 카운터에서 메뉴판대로 주문하면 음식이 나오듯이, 정해진 형식으로 요청을 보내면 결과를 돌려준다. |
| ARN | Amazon Resource Name (아마존 자원 이름) | AWS에 있는 모든 자원(서버, 사용자, 정책 등)에 붙는 고유 주소다. 예: `arn:aws:sts::161987605390:assumed-role/...`. 우편번호+상세주소처럼 자원 하나를 정확히 가리킨다. |
| AWS | Amazon Web Services (아마존 웹 서비스) | 아마존이 운영하는 인터넷 기반 컴퓨팅 대여 서비스다. 서버, 저장 공간, 네트워크를 직접 사지 않아도 인터넷으로 빌려 쓸 수 있다. |
| AZ | Availability Zone (가용 영역) | 같은 지역(리전) 안에서 물리적으로 떨어진 데이터센터 구역이다. 한쪽 건물이 고장 나도 다른 쪽이 계속 동작하도록 나눠 놓은 것이다. 서울 리전에도 여러 AZ가 있다. |
| CIDR | Classless Inter-Domain Routing (무클래스 도메인간 라우팅) | IP 주소 범위를 짧게 쓰는 표기법이다. `172.31.0.0/16`은 약 6만 5천 개의 주소 묶음을 뜻한다. |
| CLI | Command Line Interface (명령줄 인터페이스) | 마우스 대신 키보드로 글자 명령어를 입력하여 컴퓨터를 조작하는 방식이다. 검은 화면에 `aws ec2 ...`처럼 타이핑하는 것이 CLI다. AWS CLI는 AWS 서비스를 명령어로 조작하는 프로그램이다. |
| EBS | Elastic Block Store (탄력적 블록 저장소) | EC2에 연결하는 가상 하드 디스크다. 컴퓨터의 SSD 역할을 하며, 서버를 꺼도 데이터가 남아 있다. |
| EC2 | Elastic Compute Cloud (탄력적 컴퓨팅 클라우드) | AWS에서 빌려 쓰는 가상 컴퓨터(서버)다. 인터넷으로 서버를 만들고, 켜고, 끄고, 삭제할 수 있다. |
| HTTP | HyperText Transfer Protocol (하이퍼텍스트 전송 규약) | 웹 브라우저와 웹 서버가 웹 페이지를 주고받을 때 쓰는 통신 규칙이다. `HTTP/1.1 200 OK`는 '요청이 정상 처리되었다'는 뜻이다. |
| IAM | Identity and Access Management (신원 및 접근 관리) | AWS에서 '누가 무엇을 할 수 있는지' 설정하는 서비스다. 사용자마다 접근할 수 있는 서비스와 권한을 정한다. |
| IP | Internet Protocol (인터넷 규약) | 인터넷에 연결된 모든 기기에 주소를 붙여 서로 찾아갈 수 있게 하는 규칙이다. 인터넷의 '우편 주소 체계'와 같다. |
| IPv4 | Internet Protocol version 4 (인터넷 규약 버전 4) | 네 묶음 숫자의 인터넷 주소다. 예: `13.125.101.34`. 점으로 구분된 0~255 사이 숫자 네 개로 이루어진다. |
| JSON | JavaScript Object Notation (자바스크립트 객체 표기법) | 데이터를 `{"이름": "값"}` 형태로 저장하고 전달하는 텍스트 형식이다. AWS 명령 결과가 이 형식으로 나올 때가 많다. 사람도 읽을 수 있고 프로그램도 쉽게 처리할 수 있다. |
| SCP | Service Control Policy (서비스 제어 정책) | AWS Organizations에서 조직 전체에 적용하는 최상위 권한 제한 규칙이다. IAM 정책으로 허용해도 SCP가 막으면 실행되지 않는다. 회사 본사에서 내린 출입 금지 명령과 같다. |
| SSH | Secure Shell (보안 셸) | 인터넷을 통해 다른 컴퓨터에 안전하게 원격 접속하는 방법이다. 모든 데이터가 암호화되어 전송되므로 도청되지 않는다. |
| SSM | Systems Manager (시스템 매니저) | AWS에서 서버와 설정을 중앙에서 관리하는 서비스다. 여기서는 최신 운영체제 이미지(AMI)의 ID를 저장해 두는 창고(Parameter Store) 역할로 사용했다. |
| STS | Security Token Service (보안 토큰 서비스) | AWS에서 '지금 누구로 로그인되어 있는지' 확인할 때 쓰는 서비스다. `aws sts get-caller-identity` 명령으로 현재 계정과 역할을 확인한다. |
| TCP | Transmission Control Protocol (전송 제어 규약) | 인터넷에서 데이터를 빠짐 없이, 순서대로 전달하는 통신 규칙이다. 웹(포트 80), SSH(포트 22) 등의 서비스가 TCP 위에서 동작한다. 보안 그룹에서 `tcp/22`는 'SSH 접속을 허용한다'는 뜻이다. |
| VPC | Virtual Private Cloud (가상 사설 클라우드) | AWS 안에 만드는 나만의 가상 네트워크 공간이다. 아파트 단지처럼 울타리 안에서 내 서버들만 서로 통신할 수 있게 구분해 놓은 것이다. |

## 1. 실습용 계정과 리전 확인

AWS 콘솔에서 `auderyai-Team Identity Delegated Admin` 프로젝트의 새 계정에 로그인한 뒤 CloudShell(웹 브라우저에서 바로 쓸 수 있는 AWS 명령어 입력 도구)을 서울 리전 탭으로 열었다.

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

#### 출력 한 줄씩 해설

- **`{`** — JSON 형식의 시작이다. AWS CLI가 `--output json`(기본값)으로 결과를 돌려줄 때 이 중괄호(`{}`)로 감싼다.
- **`"UserId": "AROASLNZW0WHFC6E25IJJ:f4e80458-40e1-706c-50ef-53d6a3cbce44"`** — `AROASLNZW0WHFC6E25IJJ`는 IAM 역할의 고유 번호이고, 콜론(`:`) 뒤 `f4e80458-...`는 이 역할을 사용하는 현재 세션의 식별자다. 즉 '어떤 역할의 몇 번 세션인지'를 한 줄로 보여 준다.
- **`"Account": "161987605390"`** — 현재 명령이 실행되는 AWS 계정 번호다. 이 숫자가 작업 대상 계정과 일치하는지 확인한다. 다른 번호가 나오면 잘못된 계정에 로그인한 것이다.
- **`"Arn": "arn:aws:sts::161987605390:assumed-role/AccountFullAccessRole/f4e80458-..."`** — ARN 전체 주소다. `arn:aws:sts`는 STS 서비스, `161987605390`은 계정, `assumed-role`은 역할 전환(다른 역할을 빌려 쓰는 상태), `AccountFullAccessRole`은 역할 이름, 마지막은 세션 식별자다. 이 역할 이름으로 현재 권한 범위를 알 수 있다.
- **`}`** — JSON 형식의 끝이다.

이 출력은 작업 대상 계정과 역할을 확인하는 증거다.

### 명령어 상세 해설

`aws sts get-caller-identity`는 리소스를 만들기 전에 현재 AWS 로그인 신원을 확인하는 명령이다. `aws`는 AWS CLI(Command Line Interface, 명령줄 인터페이스), `sts`는 STS(Security Token Service, 보안 토큰 서비스), `get-caller-identity`는 현재 호출자의 계정과 역할을 뜻한다. 이 명령을 먼저 입력한 이유는 여러 계정 중 잘못된 계정에서 EC2를 만들면 다른 계정에 자원이 생기기 때문이다. `Account`는 계정 번호, `UserId`는 역할 세션 식별자, `Arn`은 ARN(Amazon Resource Name, 아마존 자원 이름)으로 실제 호출 주체의 전체 주소다. 이번 결과에서 `161987605390`과 `AccountFullAccessRole`을 확인했으므로 올바른 새 계정에서 작업하고 있음을 알 수 있다. 이 명령은 조회만 하므로 자원을 만들거나 삭제하지 않는다.

## 2. 조직 SCP(Service Control Policy) 오류와 조치

처음에는 서울 리전의 CloudShell과 EC2 API가 조직 SCP에 의해 차단되었다.

```text
AccessDenied ... explicit deny in a service control policy
arn:aws:organizations::085293014868:policy/o-hzuy8iefpn/service_control_policy/p-h5h1jq2z
```

#### 오류 메시지 한 줄씩 해설

- **`AccessDenied ... explicit deny in a service control policy`** — 첫 줄은 '접근 거부'를 알린다. `explicit deny`는 '명시적 거부'로, 허용 목록에 없어서가 아니라 정책이 직접 "이것은 차단한다"고 선언했다는 뜻이다. 일반적인 `AccessDenied`(IAM 권한 부족)와 달리, SCP에 의한 거부는 IAM 권한을 아무리 추가해도 해결되지 않는다.
- **`arn:aws:organizations::085293014868:policy/o-hzuy8iefpn/service_control_policy/p-h5h1jq2z`** — 거부를 일으킨 SCP 정책의 ARN이다. `085293014868`은 조직 관리 계정 번호, `o-hzuy8iefpn`은 조직 ID, `service_control_policy`는 정책 유형, `p-h5h1jq2z`는 해당 정책의 고유 ID다. 이 ARN을 보고 관리 계정에서 어떤 정책을 수정해야 하는지 찾았다.

관리 계정에서 `AdvancedModeRegionRestrictionSecurityControlPolicy`의 `RegionFloor` 허용 목록을 확인하고 `ap-northeast-2`를 추가했다. 이후 새 계정에 다시 로그인하자 서울 리전 CloudShell과 EC2 조회가 정상 동작했다.

### 오류와 조치의 의미

`explicit deny in a service control policy`는 단순히 IAM(Identity and Access Management) 정책이 부족하다는 뜻이 아니다. AWS Organizations의 SCP가 조직 전체에서 금지한 요청이라는 뜻이다. SCP는 IAM 권한이 충분해도 최종적으로 요청을 막을 수 있다. 오류의 정책 ARN에서 조직 관리 계정 `085293014868`과 정책 ID `p-h5h1jq2z`를 확인했다. 관리 계정에서 `aws:RequestedRegion` 허용 배열에 `ap-northeast-2`를 추가한 목적은 서울 리전 요청만 허용하는 것이었다. 정책을 바꾼 뒤 `aws sts get-caller-identity`와 EC2 조회를 다시 실행해 오류가 사라졌는지 검증했다.

## 3. VPC(Virtual Private Cloud)와 서브넷 확인

```bash
aws ec2 describe-vpcs --region ap-northeast-2 --query 'Vpcs[].{VpcId:VpcId,Default:IsDefault,Cidr:CidrBlock}' --output table
```

```text
VpcId                  Default  Cidr
vpc-0ee5430fcae0981fa   True     172.31.0.0/16
```

#### VPC 조회 출력 한 줄씩 해설

- **`VpcId                  Default  Cidr`** — 표의 머리글 행이다. `VpcId`는 VPC 고유 ID, `Default`는 AWS 기본 VPC인지 여부, `Cidr`는 VPC 내부 IP 주소 범위를 나타내는 열 이름이다.
- **`vpc-0ee5430fcae0981fa   True     172.31.0.0/16`** — 데이터 행이다. `vpc-0ee5430fcae0981fa`는 이 VPC의 고유 식별자로, 이후 서브넷 조회와 보안 그룹 생성에 이 값을 사용한다. `True`는 AWS가 계정 생성 시 자동으로 만든 기본 VPC라는 뜻이다(기본 VPC는 인터넷 게이트웨이와 라우팅이 미리 설정되어 있어 초보자가 바로 사용할 수 있다). `172.31.0.0/16`은 이 VPC 안에서 쓸 수 있는 내부 IP 범위로, `172.31.0.0`부터 `172.31.255.255`까지 약 65,536개 주소를 포함한다.

```bash
aws ec2 describe-subnets --region ap-northeast-2 --filters Name=vpc-id,Values=vpc-0ee5430fcae0981fa --query 'Subnets[].{SubnetId:SubnetId,AZ:AvailabilityZone,Cidr:CidrBlock,PublicIP:MapPublicIpOnLaunch}' --output table
```

조회된 서브넷 중 사용한 서브넷은 `subnet-06b64f44ae3afd3e99`이며 `PublicIP=True`였다. 퍼블릭 IP 자동 할당과 기본 VPC의 인터넷 경로를 이용하기 위해 이 서브넷을 선택했다.

### 명령어 상세 해설

`aws ec2 describe-vpcs`에서 `describe`는 AWS 자원을 읽는다는 뜻이고(여기서 `ec2`는 EC2(Elastic Compute Cloud, 가상 서버) 서비스를 가리킨다), `--region ap-northeast-2`는 서울만 조회하게 한다. `--query 'Vpcs[].{VpcId:VpcId,Default:IsDefault,Cidr:CidrBlock}'`는 긴 JSON(JavaScript Object Notation, 데이터 교환용 텍스트 형식)에서 VPC ID·기본 VPC 여부·주소 범위만 골라 새 표의 열로 이름을 붙인다. `--output table`은 사람이 읽기 쉬운 표 출력이다. `Default=True`는 AWS가 자동으로 만든 VPC라는 뜻이고 `172.31.0.0/16`은 내부에서 사용할 전체 IP 범위다.

`aws ec2 describe-subnets`는 VPC보다 작은 네트워크 구역인 서브넷을 확인한다. `--filters Name=vpc-id,Values=...`는 지정한 VPC에 속한 서브넷만 남긴다. `AvailabilityZone`은 AZ(Availability Zone, 가용 영역)로 실제 장애 분리 위치, `CidrBlock`은 CIDR(Classless Inter-Domain Routing) 표기법으로 쓴 서브넷 주소 범위, `MapPublicIpOnLaunch`는 인스턴스 생성 시 공인 IP(Internet Protocol, 인터넷 주소)를 자동 할당하는 설정이다. `PublicIP=True`인 서브넷을 선택한 이유는 외부에서 Nginx에 접속해야 했기 때문이다.

## 4. AMI(Amazon Machine Image)와 키 페어

```bash
aws ssm get-parameter --region ap-northeast-2 --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 --query 'Parameter.Value' --output text
```

```text
ami-0cf9372f49658108b
```

#### AMI 조회 출력 해설

- **`ami-0cf9372f49658108b`** — 서울 리전에서 사용할 수 있는 최신 Amazon Linux 2023 운영체제 이미지의 고유 ID다. `ami-`로 시작하는 값은 AWS가 운영체제 복사본(AMI)에 붙이는 식별자이며, 리전마다 같은 운영체제라도 ID가 다르다. 이 값을 `run-instances`의 `--image-id`에 넣으면 이 운영체제가 설치된 서버가 만들어진다. 줄이 하나뿐인 이유는 `--query 'Parameter.Value' --output text`로 값만 추출했기 때문이다.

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

### 명령어 상세 해설

`aws ssm get-parameter`에서 `ssm`은 SSM(Systems Manager, 시스템 매니저)을 가리키며, AWS SSM Parameter Store에서 값을 읽는다. 여기서는 AWS가 관리하는 `/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64` 경로에서 서울용 최신 Amazon Linux 2023 AMI ID를 가져왔다. `--query 'Parameter.Value'`는 파라미터의 값만 골라 `ami-0cf9372f49658108b`만 출력하게 한다. AMI는 운영체제 디스크의 원본이므로 정확한 ID가 필요하다.

`aws ec2 describe-key-pairs`는 서울 리전에 기존 키 이름이 있는지 먼저 확인한다. 결과가 비어 있으면 오류가 아니라 기존 키가 없다는 뜻이다. `aws ec2 create-key-pair`는 공개 키를 AWS에 등록하고 개인 키 내용(`KeyMaterial`)을 생성 직후 한 번만 반환한다. `> practice-key-seoul.pem`은 그 민감한 내용을 화면에 표시하지 않고 파일로 저장하는 셸 문법이다. `chmod 400`은 파일 소유자만 읽도록 제한한다. 개인 키 권한이 넓으면 SSH가 `UNPROTECTED PRIVATE KEY FILE` 오류로 접속을 거부할 수 있으므로 반드시 실행한다.

## 5. 보안 그룹과 SSH(Secure Shell) 출처

```bash
aws ec2 create-security-group --region ap-northeast-2 --group-name 3-1-practice-sg --description "3-1 practice security group" --vpc-id vpc-0ee5430fcae0981fa --query 'GroupId' --output text
```

```text
sg-0ec692fe736f64810
```

#### 보안 그룹 생성 출력 해설

- **`sg-0ec692fe736f64810`** — 새로 만들어진 보안 그룹의 고유 식별자다. `sg-`로 시작하는 값은 AWS가 보안 그룹(가상 방화벽)에 붙이는 ID이다. 이 ID는 이후 인바운드 규칙 추가(`authorize-security-group-ingress`), EC2 생성(`run-instances`), 보안 그룹 삭제(`delete-security-group`)에서 계속 사용한다. `--query 'GroupId' --output text`로 이 ID만 출력했다.

```bash
curl -s https://checkip.amazonaws.com
```

```text
43.203.146.76
```

#### 공인 IP 확인 출력 해설

- **`43.203.146.76`** — 현재 CloudShell 세션이 인터넷에서 보이는 출발지 공인 IPv4 주소다. 이것은 EC2의 주소가 아니라 CloudShell(AWS가 제공하는 웹 기반 터미널)이 외부와 통신할 때 사용하는 주소다. 이 주소를 뒤에서 `/32`(단일 주소)와 함께 SSH 인바운드 규칙에 넣어, 이 CloudShell에서만 EC2에 SSH 접속할 수 있도록 제한한다.

```bash
GROUP_ID=$(aws ec2 describe-security-groups --region ap-northeast-2 --filters Name=group-name,Values=3-1-practice-sg --query 'SecurityGroups[0].GroupId' --output text); aws ec2 authorize-security-group-ingress --region ap-northeast-2 --group-id "$GROUP_ID" --protocol tcp --port 22 --cidr 43.203.146.76/32
aws ec2 authorize-security-group-ingress --region ap-northeast-2 --group-id "$GROUP_ID" --protocol tcp --port 80 --cidr 0.0.0.0/0
```

#### 인바운드 규칙 추가 명령 출력 해설

`authorize-security-group-ingress` 명령이 성공하면 추가된 규칙의 JSON이 출력되거나, `Return: true`가 표시된다. 오류 없이 프롬프트가 돌아오면 규칙이 정상적으로 추가된 것이다. 만약 보안 그룹 ID가 틀리면 `InvalidGroup.NotFound` 오류가, 같은 규칙이 이미 있으면 `InvalidPermission.Duplicate` 오류가 나타난다.

- **첫 번째 규칙(포트 22)** — SSH 접속용이다. `--cidr 43.203.146.76/32`의 `/32`는 이 IP 하나만 허용한다는 뜻이다. 인터넷 전체에 SSH를 열면 누구나 접속을 시도할 수 있어 위험하므로, 현재 CloudShell 주소만 허용했다.
- **두 번째 규칙(포트 80)** — 웹(HTTP) 확인용이다. `--cidr 0.0.0.0/0`의 `0.0.0.0/0`은 모든 IPv4 주소를 뜻한다. 웹 페이지는 외부에서 접속해 확인해야 하므로 80번은 공개했다.

포트 22는 `/32`로 단일 주소만 허용했고, 포트 80은 외부 HTTP(HyperText Transfer Protocol) 확인을 위해 모든 IPv4(Internet Protocol version 4)에서 허용했다.

### 명령어 상세 해설

`create-security-group`은 VPC 안에 가상 방화벽 묶음을 만든다. `--group-name`은 이름, `--description`은 사람이 읽는 용도, `--vpc-id`는 소속 네트워크다. `--query 'GroupId' --output text`를 사용한 이유는 생성 결과 전체 JSON 대신 이후 명령에 필요한 `sg-0ec692fe736f64810`만 받기 위해서다.

`curl -s https://checkip.amazonaws.com`에서 `curl`은 웹 주소에 HTTP 요청을 보내고, `-s`는 진행 표시를 숨긴다. 출력 `43.203.146.76`은 EC2 주소가 아니라 현재 CloudShell이 인터넷에서 보이는 출발지 주소다. 이 주소를 SSH 규칙에 사용했다.

`GROUP_ID=$(...)`는 괄호 안 명령의 출력을 `GROUP_ID`라는 셸 변수에 저장한다. 이름으로 ID를 다시 조회한 이유는 긴 보안 그룹 ID를 손으로 입력하다가 오타를 내지 않기 위해서다. `authorize-security-group-ingress`는 외부에서 들어오는 규칙을 추가한다. `--protocol tcp`에서 TCP(Transmission Control Protocol)는 데이터를 빠짐 없이 전달하는 통신 규칙이며, `--port 22`는 SSH, `--cidr 43.203.146.76/32`는 그 주소 하나만 허용한다. 두 번째 규칙의 `--port 80 --cidr 0.0.0.0/0`은 웹 접속 확인을 위해 모든 IPv4에 HTTP를 공개한다.

## 6. EC2(Elastic Compute Cloud) 생성과 SSH 접속

```bash
SUBNET_ID=$(aws ec2 describe-subnets --region ap-northeast-2 --filters Name=vpc-id,Values=vpc-0ee5430fcae0981fa --query 'Subnets[0].SubnetId' --output text); aws ec2 run-instances --region ap-northeast-2 --image-id ami-0cf9372f49658108b --instance-type t3.micro --key-name practice-key-seoul --security-group-ids "$GROUP_ID" --subnet-id "$SUBNET_ID" --associate-public-ip-address --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=3-1-practice}]' --query 'Instances[0].InstanceId' --output text
```

```text
i-018b46be2cf1f9a9f
```

#### EC2 생성 출력 해설

- **`i-018b46be2cf1f9a9f`** — 새로 생성된 EC2 인스턴스(가상 서버)의 고유 식별자다. `i-`로 시작하는 값은 AWS가 EC2 인스턴스에 붙이는 ID이며, 이후 상태 확인(`describe-instances`), 중지(`stop-instances`), 시작(`start-instances`), 종료(`terminate-instances`), CloudTrail 감사 기록 조회에서 이 인스턴스를 가리키는 데 사용한다. `--query 'Instances[0].InstanceId' --output text`로 이 ID 한 줄만 출력했다.

```bash
aws ec2 describe-instances --region ap-northeast-2 --instance-ids i-018b46be2cf1f9a9f --query 'Reservations[0].Instances[0].{State:State.Name,PublicIP:PublicIpAddress,PrivateIP:PrivateIpAddress,Subnet:SubnetId}' --output table
```

첫 실행 결과:

```text
PrivateIP    PublicIP       State    Subnet
172.31.4.63  13.125.101.34  running  subnet-06b64f44ae3afd3e99
```

#### 인스턴스 상태 출력 한 줄씩 해설

- **`PrivateIP    PublicIP       State    Subnet`** — 표의 머리글 행이다. 각 열의 의미는 다음과 같다.
  - `PrivateIP`: VPC 내부에서만 사용하는 사설 IP 주소. 인터넷에서는 이 주소로 접속할 수 없다.
  - `PublicIP`: 인터넷에서 이 서버에 접속할 때 사용하는 공인 IPv4 주소.
  - `State`: 인스턴스의 현재 상태. `pending`(시작 중) → `running`(실행 중) → `stopping`(중지 중) → `stopped`(중지됨) → `shutting-down`(종료 중) → `terminated`(영구 삭제됨) 순서로 변한다.
  - `Subnet`: 인스턴스가 배치된 서브넷(VPC 안의 작은 네트워크 구역)의 ID.
- **`172.31.4.63  13.125.101.34  running  subnet-06b64f44ae3afd3e99`** — 데이터 행이다.
  - `172.31.4.63`은 VPC 내부 주소로, VPC의 `172.31.0.0/16` 범위 안에 있다. 이 주소는 인스턴스를 중지했다 다시 시작해도 바뀌지 않는다.
  - `13.125.101.34`는 AWS가 자동 할당한 공인 IPv4 주소다. SSH 접속과 외부 HTTP 테스트에 이 주소를 사용한다. 단, 인스턴스를 중지하면 이 주소는 반환되고 재시작 시 새 주소가 할당된다.
  - `running`은 서버가 정상적으로 실행 중이라는 뜻이다. 이 상태에서만 SSH 접속과 HTTP 요청이 가능하다.
  - `subnet-06b64f44ae3afd3e99`는 앞서 `PublicIP=True`로 확인한 서브넷의 ID로, 이 서브넷에 배치되었기 때문에 공인 IP가 자동 할당되었다.

### 명령어 상세 해설

이 한 줄은 먼저 `describe-subnets`로 서브넷 ID를 찾아 `SUBNET_ID` 변수에 저장한 다음, 세미콜론(`;`) 뒤에서 `run-instances`를 실행한다. `run-instances`는 실제 EC2를 만드는 명령이다. `--image-id`는 운영체제, `--instance-type t3.micro`는 실습용 서버 크기, `--key-name`은 SSH 키, `--security-group-ids`는 방화벽, `--subnet-id`는 네트워크 위치를 지정한다. `--associate-public-ip-address`는 외부 접속용 공인 IPv4를 요청하고, `--tag-specifications`는 콘솔에서 `3-1-practice`라는 이름으로 찾게 한다. `--query 'Instances[0].InstanceId' --output text`는 생성된 인스턴스 ID만 출력한다.

`describe-instances`는 만든 뒤 상태를 검증하는 조회 명령이다. `State=running`이어야 서버가 켜진 것이고, `PublicIP`는 인터넷 접속 주소, `PrivateIP`는 VPC 내부 주소, `Subnet`은 배치 위치다. 결과의 `13.125.101.34`는 이후 SSH와 첫 HTTP 테스트에 사용했다.

## 7. Nginx 설치와 HTTP(HyperText Transfer Protocol) 응답

```bash
ssh -i practice-key-seoul.pem -o StrictHostKeyChecking=no ec2-user@13.125.101.34 'sudo dnf install -y nginx && sudo systemctl enable --now nginx && curl -I http://localhost'
```

```text
HTTP/1.1 200 OK
Server: nginx/1.30.8
```

#### 내부 HTTP 응답 한 줄씩 해설

- **`HTTP/1.1 200 OK`** — HTTP 응답의 첫 줄(상태 줄)이다. `HTTP/1.1`은 사용된 HTTP 프로토콜 버전(1.1)이고, `200`은 상태 코드로 '요청이 성공했다'는 뜻이다. `OK`는 `200`의 영문 설명이다. 만약 서버가 꺼져 있거나 Nginx가 설치되지 않았으면 이 줄 대신 연결 오류(`Connection refused`)가 나온다. `404 Not Found`는 페이지가 없다는 뜻이고, `500 Internal Server Error`는 서버 내부 오류를 뜻한다.
- **`Server: nginx/1.30.8`** — HTTP 헤더 중 하나로, 응답을 보낸 웹 서버 소프트웨어의 이름과 버전이다. `nginx`는 설치한 웹 서버 프로그램, `1.30.8`은 그 버전 번호다. 이 줄이 있으면 Nginx가 정상적으로 설치되어 요청을 처리하고 있다는 증거다.

```bash
curl -I http://13.125.101.34
```

```text
HTTP/1.1 200 OK
Server: nginx/1.30.8
```

#### 외부 HTTP 응답 한 줄씩 해설

- **`HTTP/1.1 200 OK`** — 내부 테스트와 같은 성공 응답이지만, 이번에는 CloudShell에서 인터넷을 통해 공인 IP `13.125.101.34`에 요청했다. 이 줄이 나온다는 것은 다음 네 가지가 모두 정상이라는 뜻이다: (1) EC2에 공인 IP가 할당되어 있고, (2) VPC 인터넷 게이트웨이가 작동하며, (3) 보안 그룹이 80번 포트를 허용하고 있고, (4) Nginx가 80번 포트에서 요청을 받고 있다.
- **`Server: nginx/1.30.8`** — 외부에서도 Nginx가 응답을 처리했음을 확인하는 헤더다. 만약 보안 그룹에서 80번 포트가 막혀 있었다면 이 줄까지 도달하지 못하고 연결 시간 초과(`Connection timed out`) 오류가 발생했을 것이다.

내부와 외부 모두 `200 OK`를 확인했다. 이는 Nginx, 퍼블릭 IP, 인터넷 경로, 보안 그룹 포트 80이 정상 작동했음을 뜻한다.

### 명령어 상세 해설

`ssh`는 암호화된 원격 터미널 연결을 만든다. `-i practice-key-seoul.pem`은 접속 증명에 사용할 개인 키, `-o StrictHostKeyChecking=no`는 첫 접속 때 호스트 지문 질문을 생략하는 옵션, `ec2-user@13.125.101.34`는 Amazon Linux 기본 사용자와 공인 IP다. 작은따옴표 안의 세 명령은 EC2 내부에서 차례로 실행된다. `sudo dnf install -y nginx`는 Nginx 패키지를 설치하고 `-y`는 확인 질문에 자동 동의한다. `sudo systemctl enable --now nginx`는 지금 서비스를 시작하고 재부팅 때도 자동 시작하도록 등록한다. `curl -I http://localhost`의 `-I`는 본문 대신 HTTP 헤더만 요청한다. `HTTP/1.1 200 OK`는 웹 서버가 정상 페이지를 반환했다는 뜻이다.

두 번째 `curl -I http://13.125.101.34`는 CloudShell에서 외부 공인 IP로 요청한다. 내부 localhost 테스트만 성공하면 Nginx 자체만 확인한 것이므로, 외부 테스트를 추가해 인터넷 게이트웨이·라우팅·보안 그룹 80번·공인 IP 경로까지 확인했다.

## 8. 보너스 과제

```bash
aws ec2 stop-instances --region ap-northeast-2 --instance-ids i-018b46be2cf1f9a9f --query 'StoppingInstances[0].CurrentState.Name' --output text
aws ec2 wait instance-stopped --region ap-northeast-2 --instance-ids i-018b46be2cf1f9a9f
aws ec2 start-instances --region ap-northeast-2 --instance-ids i-018b46be2cf1f9a9f --query 'StartingInstances[0].CurrentState.Name' --output text
aws ec2 wait instance-running --region ap-northeast-2 --instance-ids i-018b46be2cf1f9a9f
```

#### 보너스 과제 명령어 출력 해설

이 네 명령은 순서대로 실행한다.

1. **`stop-instances` 출력: `stopping`** — 인스턴스 중지가 시작되었다는 뜻이다. 즉시 꺼지는 것이 아니라 내부 운영체제 종료 절차를 거치므로 `stopping` 상태가 잠시 유지된다.
2. **`wait instance-stopped` 출력: (없음)** — 출력이 없는 것이 정상이다. 인스턴스가 `stopped` 상태가 될 때까지 자동으로 기다리며, 성공하면 아무것도 출력하지 않고 셸 프롬프트가 돌아온다. 오류가 있으면 오류 메시지가 출력된다.
3. **`start-instances` 출력: `pending`** — 인스턴스가 다시 시작되는 중이라는 뜻이다. 서버가 부팅되면 `running`으로 바뀐다.
4. **`wait instance-running` 출력: (없음)** — 마찬가지로 출력이 없는 것이 정상이다. 인스턴스가 `running` 상태가 될 때까지 기다린다.

중지 후 `describe-instances`로 확인한 결과는 `stopped`, 퍼블릭 IP `None`, 프라이빗 IP `172.31.4.63`이었다. 다시 시작한 뒤에는 `running`, 프라이빗 IP `172.31.4.63`, 퍼블릭 IP `52.79.177.42`였다.

```bash
curl -I http://52.79.177.42
```

```text
HTTP/1.1 200 OK
Server: nginx/1.30.8
```

#### 재시작 후 HTTP 응답 한 줄씩 해설

- **`HTTP/1.1 200 OK`** — 재시작 후 새 공인 IP `52.79.177.42`로 보낸 HTTP 요청이 성공했다는 뜻이다. 인스턴스를 중지했다 다시 시작해도 Nginx 서비스가 `systemctl enable`로 자동 시작되게 해 놓았으므로 웹 서버가 정상 작동한다.
- **`Server: nginx/1.30.8`** — 중지 전과 같은 Nginx가 응답하고 있다. 인스턴스를 중지해도 EBS 디스크의 데이터(설치된 프로그램 포함)는 보존되기 때문에 Nginx가 다시 설치 없이 작동한다.

프라이빗 IP와 인스턴스·EBS(Elastic Block Store, 가상 하드 디스크)는 남았고, 자동 할당 공인 IP는 중지 때 사라졌다가 재시작 때 새 주소로 바뀌었다.

### 명령어 상세 해설

`stop-instances`는 인스턴스를 끄지만 삭제하지 않는다. 따라서 EBS와 프라이빗 네트워크 정보는 보존된다. `wait instance-stopped`는 상태가 실제 `stopped`가 될 때까지 기다리며 성공해도 출력이 없다. `start-instances`는 같은 인스턴스를 다시 켜고 `wait instance-running`은 실행 상태가 될 때까지 기다린다. 중지 전후의 IP를 비교하려고 `describe-instances`를 다시 조회했다. 자동 할당 공인 IP는 중지 때 반환되므로 `None`이 되고, 다시 시작하면 새 주소가 부여된다. 프라이빗 IP가 그대로인 것은 VPC 내부 주소가 유지되었기 때문이다. 마지막 `curl -I http://52.79.177.42`는 새 공인 IP가 실제로 Nginx에 연결되는지 검증한다.

## 9. CloudTrail 확인

```bash
aws cloudtrail describe-trails --region ap-northeast-2 --query 'trailList[].{Name:Name,HomeRegion:HomeRegion,LogFileValidation:LogFileValidationEnabled}' --output table
```

별도 트레일 목록은 비어 있었다. 기본 이벤트 기록에서 다음을 확인했다.

```bash
aws cloudtrail lookup-events --region ap-northeast-2 --lookup-attributes AttributeKey=EventName,AttributeValue=RunInstances --max-results 5 --query 'Events[].{Time:EventTime,User:Username,Event:EventName}' --output table
aws cloudtrail lookup-events --region ap-northeast-2 --lookup-attributes AttributeKey=EventName,AttributeValue=StopInstances --max-results 5 --query 'Events[].{Time:EventTime,User:Username,Event:EventName}' --output table
aws cloudtrail lookup-events --region ap-northeast-2 --lookup-attributes AttributeKey=EventName,AttributeValue=StartInstances --max-results 5 --query 'Events[].{Time:EventTime,User:Username,Event:EventName}' --output table
aws cloudtrail lookup-events --region ap-northeast-2 --lookup-attributes AttributeKey=EventName,AttributeValue=TerminateInstances --max-results 50 --query 'Events[].{Time:EventTime,User:Username,Event:EventName,Resources:Resources}' --output table
```

#### CloudTrail 조회 출력 해설

각 `lookup-events` 명령의 출력은 `--output table` 형식의 표이며, 열은 다음과 같다.

- **`Time`(= `EventTime`)** — 해당 API가 호출된 시각이다. UTC(세계 표준시) 형식으로 기록된다. 한국 시간(KST)으로 변환하려면 9시간을 더한다. 예: `2026-12-28T03:06:34+00:00` UTC = `2026-12-28 12:06:34 KST`.
- **`User`(= `Username`)** — API를 호출한 세션 식별자다. `f4e80458-40e1-706c-50ef-53d6a3cbce44`는 `AccountFullAccessRole`로 로그인한 세션을 가리킨다. 다른 사용자가 같은 인스턴스를 조작했다면 여기에 다른 값이 나타난다.
- **`Event`(= `EventName`)** — 호출된 API 이름이다. `RunInstances`(생성), `StopInstances`(중지), `StartInstances`(시작), `TerminateInstances`(종료)가 각각의 인스턴스 수명주기 단계를 기록한다.
- **`Resources`** — `TerminateInstances` 조회에만 포함한 열로, 종료된 자원의 유형(`AWS::EC2::Instance`)과 ID(`i-018b46be2cf1f9a9f`)를 표시한다. 이 정보로 올바른 인스턴스가 종료되었는지 확인한다.

조회 결과: `RunInstances`는 `2026-12-28T03:06:34+00:00`, `StopInstances`는 `2026-12-28T03:09:56+00:00`, `StartInstances`는 `2026-12-28T03:12:32+00:00`, `TerminateInstances`는 `2026-12-28T08:45:01+00:00`에 기록되었다. 사용자 표시는 모두 `f4e80458-40e1-706c-50ef-53d6a3cbce44`였다. `TerminateInstances`의 리소스는 `i-018b46be2cf1f9a9f` (`AWS::EC2::Instance`)였다. 종료 이벤트 조회 증빙 파일은 `codex-clipboard-35d0b7d9-e066-4995-b6ce-0f6d26ad500a.png`이다.

### 명령어 상세 해설

`describe-trails`는 계정에 별도로 만든 CloudTrail 저장 트레일이 있는지 확인한다. 결과가 비어 있어도 기본 이벤트 기록 조회가 불가능하다는 뜻은 아니다. `lookup-events`는 최근 이벤트 기록에서 API 이름을 검색한다. `--lookup-attributes AttributeKey=EventName,AttributeValue=RunInstances`는 생성 이벤트만 고르고, `--max-results 5`는 최대 5건, `--query`는 `EventTime`, `Username`, `EventName`만 추출한다. 같은 구조에서 `RunInstances`를 `StopInstances`, `StartInstances`, `TerminateInstances`로 바꾸면 각각 중지·시작·종료 기록을 조회할 수 있다. `Time`은 UTC 시각이고 `User`는 호출 세션 식별자다.

## 10. AI API 호출 기록

새 계정 서울 리전 실습에서 AI API 호출을 실행했다는 출력 원문은 제공된 기록에 포함되어 있지 않다. 이전 시드니 리전 보고서의 API 호출 내용을 서울 실습 결과처럼 복사하지 않았다.

과제 제출 전에는 새 계정의 인스턴스 안에서 실제로 API를 호출한 뒤 선택한 서비스, 모델, 환경변수 이름, 응답 상태 코드, 응답 본문 원문, 사용 후 키 제거 결과를 이 절에 추가해야 한다. API 키 값은 이 파일에 직접 기록하지 않는다.

### 명령어를 기록할 때의 실행 원칙

AI API 호출에는 보통 `export AI_API_KEY='실제 키'`처럼 환경변수를 설정하고, `curl`의 헤더에서 `${AI_API_KEY}`를 참조한다. 키를 명령어·코드·문서에 직접 쓰지 않는 이유는 셸 기록과 Git 저장소에 비밀 값이 남을 수 있기 때문이다. 호출 뒤에는 `unset AI_API_KEY`로 현재 셸의 키를 제거하고, `echo`로 키 값 자체가 아니라 설정 여부만 확인한다. 이 서울 실습에는 실제 AI API 출력 원문이 제공되지 않았으므로 명령과 응답을 추정해 채우지 않았다.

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

#### 정리 명령 출력 한 줄씩 해설

1. **`terminate-instances` → `shutting-down`** — 인스턴스 영구 삭제가 시작되었다는 뜻이다. `stopping`(중지)과 달리 `shutting-down`은 되돌릴 수 없는 삭제 과정이다. 잠시 후 `terminated` 상태가 된다.
2. **`wait instance-terminated` → (출력 없음)** — 인스턴스가 완전히 `terminated` 상태가 될 때까지 기다린다. 출력 없이 프롬프트가 돌아오면 성공이다. 이 명령이 끝나야 인스턴스에 연결된 네트워크 인터페이스가 해제되어 보안 그룹을 삭제할 수 있다.
3. **`delete-security-group` → `Return: true`** — 보안 그룹 삭제가 성공했다는 뜻이다. `Return: true`는 AWS CLI가 삭제 API의 성공 응답을 표시한 것이다. 만약 아직 인스턴스가 연결되어 있으면 `DependencyViolation` 오류가 나온다.
4. **`delete-key-pair` → `Return: true`** — AWS에 등록된 키 페어(공개 키) 삭제가 성공했다는 뜻이다. 이 명령은 AWS 서버의 공개 키 등록만 삭제하며, CloudShell에 저장된 개인 키 파일(`practice-key-seoul.pem`)은 별도로 삭제해야 한다.
5. **`rm practice-key-seoul.pem` → (쓰기 보호 확인 후 삭제)** — `chmod 400`으로 읽기 전용이 된 파일이므로 `rm`이 삭제 확인을 요청한다. `y`를 입력하면 삭제된다.
6. **`test -e ... && ... || ...` → `파일이 삭제되었습니다`** — `test -e`가 파일이 존재하지 않는다고 판단했으므로 `||` 뒤의 메시지가 출력되었다. 개인 키 파일이 완전히 제거되었음을 확인하는 안전 검증이다.
7. **`describe-volumes --filters Name=status,Values=available` → (데이터 행 없음)** — 표의 헤더만 있고 데이터 행이 없다는 뜻이다. `available`은 인스턴스에 연결되지 않은 채 남아 있는 EBS 볼륨의 상태인데, 행이 없으므로 남은 미연결 볼륨이 없다. 만약 행이 있으면 해당 볼륨의 ID를 확인하고 불필요하면 수동으로 삭제해야 비용이 발생하지 않는다.

### 명령어 상세 해설

`terminate-instances`는 `stop-instances`와 달리 EC2를 영구 종료하므로 증빙을 모두 저장한 뒤 마지막에 실행한다. `shutting-down`은 종료 시작 알림이다. `wait instance-terminated`는 완전 종료까지 기다리고 성공 시 출력이 없다. `delete-security-group`은 실습용 보안 그룹을 삭제하며 `Return: true`가 성공 표시다. `delete-key-pair`는 AWS에 등록된 공개 키를 삭제하고, `rm practice-key-seoul.pem`은 CloudShell에 남은 개인 키 파일을 삭제한다. 쓰기 보호 질문이 나오면 `y`를 입력한다. `test -e ... && ... || ...`는 파일이 실제로 남았는지 검사하는 셸 조건문이다. 마지막 `describe-volumes --filters Name=status,Values=available`은 어느 인스턴스에도 연결되지 않은 EBS가 남았는지 확인한다. 표에 행이 없으면 미연결 볼륨이 없는 것이고, 행이 있으면 볼륨 ID와 크기를 확인해야 한다.

## 12. 명령어별 목적과 사용 방법

아래는 이 문서에 등장한 명령어를 초보자 기준으로 다시 설명한 내용이다. AWS CLI 명령은 AWS 서비스를 조회하거나 변경하고, `ssh`, `curl`, `chmod`, `rm`, `test`는 컴퓨터나 원격 서버를 다루는 일반 명령이다.

### 계정과 네트워크 확인 명령

```bash
aws sts get-caller-identity
```

- `aws`: AWS CLI 프로그램을 실행한다.
- `sts`: 현재 로그인 신원을 확인하는 AWS Security Token Service를 선택한다.
- `get-caller-identity`: 현재 명령을 실행하는 계정 번호와 역할 ARN을 조회한다.
- 목적: 여러 AWS 계정을 오가며 실수하지 않도록 작업 시작 전에 계정을 확인한다.
- 출력 읽기: `Account`가 `161987605390`인지, `Arn`에 `AccountFullAccessRole`이 있는지 확인한다.

```bash
aws ec2 describe-vpcs --region ap-northeast-2 --query 'Vpcs[].{VpcId:VpcId,Default:IsDefault,Cidr:CidrBlock}' --output table
```

기본 VPC 목록을 조회한다. `--region`은 서울 리전을 지정하고, `--query`는 긴 JSON 중 VPC ID·기본 여부·CIDR만 고르며, `--output table`은 표로 보여 준다. `Default=True`는 AWS가 기본으로 만든 VPC라는 뜻이고 `172.31.0.0/16`은 VPC 내부 주소 범위다.

```bash
aws ec2 describe-subnets --region ap-northeast-2 --filters Name=vpc-id,Values=vpc-0ee5430fcae0981fa --query 'Subnets[].{SubnetId:SubnetId,AZ:AvailabilityZone,Cidr:CidrBlock,PublicIP:MapPublicIpOnLaunch}' --output table
```

지정한 VPC 안의 서브넷을 조회한다. `--filters`는 다른 VPC의 서브넷을 제외하고, `AZ`는 가용 영역, `Cidr`는 서브넷 주소 범위, `PublicIP`는 새 인스턴스에 공인 IP를 자동으로 붙일 수 있는지를 뜻한다. `PublicIP=True`인 서브넷을 선택한 이유는 외부 HTTP 접속을 확인해야 했기 때문이다.

```bash
aws ssm get-parameter --region ap-northeast-2 --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 --query 'Parameter.Value' --output text
```

SSM Parameter Store에서 AWS가 관리하는 최신 Amazon Linux 2023 AMI ID를 가져온다. `--name`은 AWS가 정해 둔 파라미터 경로이고, `--output text`는 AMI ID만 한 줄로 출력한다. 목적은 오래되거나 다른 리전의 AMI ID를 임의로 사용하지 않는 것이다.

### 키 페어와 파일 권한 명령

```bash
aws ec2 describe-key-pairs --region ap-northeast-2 --query 'KeyPairs[].KeyName' --output table
```

서울 리전에 이미 등록된 키 페어 이름을 확인한다. 행이 없고 오류도 없으면 기존 키가 없는 것이므로 새 키를 만들 수 있다.

```bash
aws ec2 create-key-pair --region ap-northeast-2 --key-name practice-key-seoul --query 'KeyMaterial' --output text > practice-key-seoul.pem
```

새 키 페어를 만들고 SSH 개인 키를 파일에 저장한다. `--key-name`은 AWS에 등록할 키 이름, `KeyMaterial`은 한 번만 반환되는 개인 키 내용, `>`는 화면 대신 파일로 저장하는 셸 기능이다. 개인 키는 다시 다운로드할 수 없으므로 이때 파일로 저장해야 한다. 파일 내용은 화면·문서·GitHub에 복사하면 안 된다.

```bash
chmod 400 practice-key-seoul.pem
```

`chmod`는 Linux 파일 권한을 바꾼다. 숫자 `400`은 소유자에게 읽기 권한만 주고 다른 사용자에게는 권한을 주지 않는다. SSH가 개인 키를 다른 사용자가 읽을 수 있다고 판단해 접속을 거부하는 문제를 막기 위해 실행한다. 성공해도 출력이 없는 것이 정상이다.

### 보안 그룹과 IP 제한 명령

```bash
aws ec2 create-security-group --region ap-northeast-2 --group-name 3-1-practice-sg --description "3-1 practice security group" --vpc-id vpc-0ee5430fcae0981fa --query 'GroupId' --output text
```

지정한 VPC에 실습 전용 보안 그룹을 만든다. `--group-name`은 사람이 읽는 이름, `--description`은 용도 설명, `--vpc-id`는 그룹이 속할 VPC다. 결과의 `sg-...` 값은 이후 규칙 추가와 삭제에 사용하는 실제 식별자(ID, Identifier)다.

```bash
curl -s https://checkip.amazonaws.com
```

현재 CloudShell 컴퓨터가 인터넷에서 보이는 공인 IPv4를 확인한다. `curl`은 웹 주소에 요청하고 `-s`는 불필요한 진행 표시를 숨긴다. 출력 `43.203.146.76`을 `/32`와 함께 사용해 SSH를 본인 주소 한 곳으로 제한했다.

```bash
GROUP_ID=$(aws ec2 describe-security-groups --region ap-northeast-2 --filters Name=group-name,Values=3-1-practice-sg --query 'SecurityGroups[0].GroupId' --output text); aws ec2 authorize-security-group-ingress --region ap-northeast-2 --group-id "$GROUP_ID" --protocol tcp --port 22 --cidr 43.203.146.76/32
```

앞부분은 보안 그룹 이름으로 ID를 찾아 `GROUP_ID` 변수에 저장한다. 세미콜론 뒤 명령은 그 ID에 인바운드 규칙을 추가한다. `tcp` 22번 포트는 SSH이고 `/32`는 단일 IPv4 주소를 뜻한다. 목적은 인터넷 전체에 SSH를 공개하지 않는 것이다.

```bash
aws ec2 authorize-security-group-ingress --region ap-northeast-2 --group-id "$GROUP_ID" --protocol tcp --port 80 --cidr 0.0.0.0/0
```

TCP 80번 HTTP 포트를 모든 IPv4 주소(`0.0.0.0/0`)에 연다. 웹 페이지는 외부에서 확인해야 하므로 80번은 공개했지만, 관리용 SSH 22번은 공개하지 않았다.

### 인스턴스 생성과 접속 명령

```bash
SUBNET_ID=$(aws ec2 describe-subnets --region ap-northeast-2 --filters Name=vpc-id,Values=vpc-0ee5430fcae0981fa --query 'Subnets[0].SubnetId' --output text); aws ec2 run-instances --region ap-northeast-2 --image-id ami-0cf9372f49658108b --instance-type t3.micro --key-name practice-key-seoul --security-group-ids "$GROUP_ID" --subnet-id "$SUBNET_ID" --associate-public-ip-address --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=3-1-practice}]' --query 'Instances[0].InstanceId' --output text
```

앞부분은 사용할 서브넷 ID를 `SUBNET_ID`에 저장한다. `run-instances`가 실제 EC2를 만든다. `--image-id`는 운영체제, `--instance-type`은 서버 크기, `--key-name`은 SSH 키, `--security-group-ids`는 방화벽 규칙, `--subnet-id`는 네트워크 위치, `--associate-public-ip-address`는 외부 IPv4 자동 할당, `--tag-specifications`는 콘솔 식별용 이름이다. `Instances[0].InstanceId`만 출력해 새 인스턴스 ID를 바로 기록했다.

```bash
aws ec2 describe-instances --region ap-northeast-2 --instance-ids i-018b46be2cf1f9a9f --query 'Reservations[0].Instances[0].{State:State.Name,PublicIP:PublicIpAddress,PrivateIP:PrivateIpAddress,Subnet:SubnetId}' --output table
```

생성된 인스턴스의 상태와 주소를 확인한다. `State`는 실행 상태, `PublicIP`는 인터넷 주소, `PrivateIP`는 VPC 내부 주소, `Subnet`은 배치된 서브넷이다. `running`과 공인 IP가 있어야 SSH와 외부 HTTP를 진행할 수 있다.

```bash
ssh -i practice-key-seoul.pem -o StrictHostKeyChecking=no ec2-user@13.125.101.34 'sudo dnf install -y nginx && sudo systemctl enable --now nginx && curl -I http://localhost'
```

`ssh`는 원격 Linux에 접속한다. `-i`는 개인 키, `StrictHostKeyChecking=no`는 최초 호스트 지문 질문을 생략, `ec2-user@...`는 Amazon Linux 기본 사용자와 주소다. 작은따옴표 안의 명령은 EC2 안에서 실행된다. `dnf install -y nginx`는 Nginx를 설치하고, `systemctl enable --now nginx`는 지금 시작하면서 재부팅 후에도 자동 시작하게 하며, `curl -I`는 본문 없이 HTTP 헤더만 확인한다. `HTTP/1.1 200 OK`는 서버가 정상 응답했다는 뜻이다.

```bash
curl -I http://13.125.101.34
```

CloudShell에서 인스턴스 외부 주소로 HTTP HEAD 요청을 보낸다. 내부 `localhost`가 아니라 외부 주소로도 `200 OK`를 확인해야 인터넷 게이트웨이·라우팅·보안 그룹 80번·Nginx가 연결되어 있음을 알 수 있다.

### 보너스와 감사 기록 명령

```bash
aws ec2 stop-instances --region ap-northeast-2 --instance-ids i-018b46be2cf1f9a9f --query 'StoppingInstances[0].CurrentState.Name' --output text
aws ec2 wait instance-stopped --region ap-northeast-2 --instance-ids i-018b46be2cf1f9a9f
aws ec2 start-instances --region ap-northeast-2 --instance-ids i-018b46be2cf1f9a9f --query 'StartingInstances[0].CurrentState.Name' --output text
aws ec2 wait instance-running --region ap-northeast-2 --instance-ids i-018b46be2cf1f9a9f
```

`stop-instances`는 서버를 끄지만 인스턴스와 EBS를 보존한다. `wait instance-stopped`는 완전히 꺼질 때까지 기다린다. `start-instances`는 다시 켜고 `wait instance-running`은 실행 상태까지 기다린다. `wait` 성공 시 출력이 없는 것이 정상이다. 이 과정을 통해 프라이빗 IP는 유지되고 자동 공인 IP는 바뀌는지 확인했다.

```bash
curl -I http://52.79.177.42
```

재시작 후 새 공인 IP로 HTTP를 다시 확인한다. `200 OK`면 IP가 바뀐 뒤에도 Nginx 서비스가 정상임을 뜻한다.

```bash
aws cloudtrail describe-trails --region ap-northeast-2 --query 'trailList[].{Name:Name,HomeRegion:HomeRegion,LogFileValidation:LogFileValidationEnabled}' --output table
```

별도로 만든 CloudTrail 트레일 구성을 조회한다. 표가 비면 별도 트레일이 없다는 뜻이며, 아래 기본 이벤트 기록 조회와는 다른 개념이다.

```bash
aws cloudtrail lookup-events --region ap-northeast-2 --lookup-attributes AttributeKey=EventName,AttributeValue=RunInstances --max-results 5 --query 'Events[].{Time:EventTime,User:Username,Event:EventName}' --output table
```

CloudTrail에서 EC2 생성 API인 `RunInstances` 이벤트를 검색한다. `Time`은 기록 시각, `User`는 호출 세션, `Event`는 작업 이름이다. `StopInstances`, `StartInstances`, `TerminateInstances`로 바꾸면 각각 중지·시작·종료 기록을 찾을 수 있다.

### 정리 명령

```bash
aws ec2 terminate-instances --region ap-northeast-2 --instance-ids i-018b46be2cf1f9a9f --query 'TerminatingInstances[0].CurrentState.Name' --output text
```

인스턴스를 영구 종료한다. `stop`과 달리 되돌릴 수 없으므로 캡처와 로그를 모두 저장한 뒤 마지막에 실행한다. `shutting-down`은 종료가 시작되었다는 뜻이다.

```bash
aws ec2 wait instance-terminated --region ap-northeast-2 --instance-ids i-018b46be2cf1f9a9f
```

실제 `terminated`가 될 때까지 기다린다. 이 명령이 성공해야 연결된 네트워크 인터페이스가 사라져 보안 그룹을 삭제할 수 있다.

```bash
aws ec2 delete-security-group --region ap-northeast-2 --group-id sg-0ec692fe736f64810
```

실습용 보안 그룹을 삭제한다. `Return: true`는 성공이다. 기본 보안 그룹은 AWS 기본 자원이므로 삭제 대상이 아니다.

```bash
aws ec2 delete-key-pair --region ap-northeast-2 --key-name practice-key-seoul
```

AWS에 저장된 키 페어 등록을 삭제한다. 이 명령은 CloudShell의 개인 키 파일을 지우지 않으므로 `rm`을 별도로 실행해야 한다.

```bash
rm practice-key-seoul.pem
test -e practice-key-seoul.pem && echo "파일이 남아 있습니다" || echo "파일이 삭제되었습니다"
```

`rm`은 개인 키 파일을 삭제한다. 쓰기 보호 확인이 나오면 `y`를 입력한다. `test -e`는 파일 존재 여부를 검사하고, `&&`와 `||`는 검사 결과에 따라 메시지를 출력한다.

```bash
aws ec2 describe-volumes --region ap-northeast-2 --filters Name=status,Values=available --query 'Volumes[].{VolumeId:VolumeId,Size:Size,State:State}' --output table
```

종료 후 연결되지 않고 남은 EBS 볼륨을 검색한다. 표에 행이 없으면 `available` 상태의 미연결 볼륨이 없는 것이다. 행이 있으면 볼륨 ID와 크기를 확인한 뒤 비용 발생 여부를 검토해야 한다.
