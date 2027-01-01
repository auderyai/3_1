# 클라우드 자원 점검 및 정리 체크리스트

이 문서는 새 계정 `161987605390`의 서울 리전 3-1 실습에 사용한 자원과 정리 결과를 기록한다.
시드니 리전의 이전 실습 자원은 이 보고서에 포함하지 않는다.

## 이 문서에 나오는 약어 설명

이 문서에 등장하는 약어를 정리했다. 클라우드를 처음 접하는 사용자도 이해할 수 있도록 쉽게 풀어 설명한다.

| 약어 | 원래 용어 | 쉬운 설명 |
|---|---|---|
| API | Application Programming Interface (응용 프로그램 인터페이스) | 프로그램끼리 정보를 주고받기 위한 약속된 창구다. 정해진 형식으로 요청을 보내면 결과를 돌려준다. AWS에서도 서버를 만들거나 삭제할 때 내부적으로 API를 호출한다. |
| AWS | Amazon Web Services (아마존 웹 서비스) | 아마존이 운영하는 인터넷 기반 컴퓨팅 대여 서비스다. 서버, 저장 공간, 네트워크 장비를 직접 사지 않아도 인터넷으로 빌려 쓸 수 있다. |
| CIDR | Classless Inter-Domain Routing (무클래스 도메인간 라우팅) | IP 주소 범위를 짧게 쓰는 표기법이다. 예를 들어 `172.31.0.0/16`은 `172.31.0.0`부터 `172.31.255.255`까지 약 6만 5천 개의 주소 묶음을 뜻한다. 뒤의 `/16`이 범위 크기를 나타낸다. |
| EBS | Elastic Block Store (탄력적 블록 저장소) | EC2 가상 서버에 연결하는 가상 하드 디스크다. 내 컴퓨터의 SSD나 하드 드라이브 역할을 하며, 서버를 꺼도 저장된 파일이 남아 있다. 단, 서버를 삭제(종료)하면 기본 설정에서는 함께 삭제된다. |
| EC2 | Elastic Compute Cloud (탄력적 컴퓨팅 클라우드) | AWS에서 빌려 쓰는 가상 컴퓨터(서버)다. 실제 컴퓨터를 구매하지 않아도 인터넷으로 서버를 만들고, 켜고, 끄고, 삭제할 수 있다. |
| HTTP | HyperText Transfer Protocol (하이퍼텍스트 전송 규약) | 웹 브라우저와 웹 서버가 웹 페이지를 주고받을 때 쓰는 통신 규칙이다. `HTTP/1.1 200 OK`는 '요청이 정상 처리되었다'는 뜻이다. |
| ID | Identifier (식별자) | 자원을 하나하나 구분하기 위한 고유 번호다. 예: 인스턴스 `i-018b46be2cf1f9a9f`, 보안 그룹 `sg-0ec692fe736f64810`. 주민등록번호처럼 같은 값이 둘 없다. |
| IP | Internet Protocol (인터넷 규약) | 인터넷에 연결된 모든 기기에 주소를 붙여 서로 찾아갈 수 있게 하는 규칙이다. 인터넷의 '우편 주소 체계'와 같다. |
| IPv4 | Internet Protocol version 4 (인터넷 규약 버전 4) | 네 묶음의 숫자로 이루어진 인터넷 주소 형식이다. 예: `13.125.101.34`. 점(`.`)으로 구분된 0~255 사이 숫자 네 개로 이루어진다. 집 주소처럼, 이 숫자를 알아야 해당 서버에 접속할 수 있다. |
| KST | Korea Standard Time (한국 표준시) | 한국에서 사용하는 시간이다. 세계 표준시(UTC)보다 9시간 빠르다. 예: UTC 오전 3시 = KST 정오 12시. AWS 로그는 UTC로 기록되므로 한국 시간으로 바꾸려면 9시간을 더한다. |
| UTC | Coordinated Universal Time (협정 세계시) | 전 세계가 기준으로 삼는 표준 시간이다. 영국 런던의 겨울 시각과 같다. AWS CloudTrail 등의 로그가 이 시간으로 기록된다. 한국은 UTC+9이므로 UTC에 9시간을 더하면 한국 시간이 된다. |
| VPC | Virtual Private Cloud (가상 사설 클라우드) | AWS 안에 만드는 나만의 가상 네트워크 공간이다. 아파트 단지처럼 울타리 안에서 내 서버들만 서로 통신할 수 있게 구분해 놓은 것이다. 서버를 만들 때 반드시 하나의 VPC 안에 배치해야 한다. |

## 작업 환경

| 항목 | 실제 값 |
|---|---|
| AWS(Amazon Web Services) 계정 | `161987605390` |
| 조직 관리 계정 | `085293014868` |
| 리전 | 서울 `ap-northeast-2` |
| VPC(Virtual Private Cloud) | `vpc-0ee5430fcae0981fa` |
| VPC CIDR(Classless Inter-Domain Routing) | `172.31.0.0/16` |
| 인스턴스 유형 | `t3.micro` |
| 운영체제 | Amazon Linux 2023 |

## 자원 점검 표

| 자원 | 식별자 | 생성 시각 | 과금 시작 시점 | 정리 후 조회 결과 |
|---|---|---|---|---|
| EC2(Elastic Compute Cloud) 인스턴스 | `i-018b46be2cf1f9a9f` | AWS 생성 시각: CloudTrail `RunInstances` `2026-12-28T03:06:34+00:00`(UTC, 협정 세계시) / 생성 결과 출력 증빙 시각: `2026-12-28 12:07:14 KST`(Korea Standard Time, 한국 표준시) | 인스턴스가 실행된 시점. `t3.micro` 사용량과 EBS(Elastic Block Store) 사용량이 비용 기준이 될 수 있음 | 종료 요청 후 `wait instance-terminated` 성공 |
| 키 페어 | `practice-key-seoul` | `2026-12-28 12:00:19 KST (증빙 제출 시각이며 실제 생성 시각은 아님)` | 키 페어 자체에는 일반적인 EC2 사용 요금 없음 | AWS 등록 키 페어 삭제 성공, `Return: true` |
| EBS 루트 볼륨 | `해당 없음(증빙 사진에 별도 볼륨 ID 없음)` | `해당 없음(증빙 사진에 생성 시각 없음)` | 볼륨이 생성되어 저장 공간을 사용하는 동안 | `available` 볼륨 조회 결과 없음 |
| 보안 그룹 | `sg-0ec692fe736f64810` (`3-1-practice-sg`) | `2026-12-28 12:02:05 KST (생성 명령 결과 사진 제출 시각)` | 보안 그룹 자체에는 일반적인 사용 요금 없음 | 삭제 성공, `Return: true` |
| 공인 IPv4(Internet Protocol version 4) 주소 | 최종 주소 `52.79.177.42` | `2026-12-28 12:13:47 KST (재시작 후 주소 확인 사진 제출 시각)` | 인스턴스에 공인 IPv4가 연결되어 사용될 때의 AWS 요금 정책을 확인해야 함 | 인스턴스 종료로 더 이상 연결되지 않음 |

표의 사진 시각은 AWS API가 자원을 만든 정확한 시각이 아니라, 해당 결과가 담긴 증빙 사진이 대화에 제출된 시각이다. AWS 내부 생성 시각이 사진에 직접 표시되지 않은 경우에는 이 사실을 괄호로 명시했다. EC2 생성 시각만 CloudTrail의 `RunInstances` 기록으로 확인했다.

### 사진 제출 시각을 사용한 근거

| 표 항목 | 증빙 사진 파일 | 파일 생성 시각 |
|---|---|---|
| 키 페어가 없음을 확인한 시점 | `codex-clipboard-53b23323-0bd1-4774-bd64-57979ce1acf6.png` | `2026-12-28 12:00:19 KST` |
| 보안 그룹 생성 결과 | `codex-clipboard-47f1cd00-1272-4cb6-93fb-9c21bb9dcef5.png` | `2026-12-28 12:02:05 KST` |
| 최초 공인 IP 확인 | `codex-clipboard-f5c0caf7-31f5-4298-9a49-65a60740e47c.png` | `2026-12-28 12:07:14 KST` |
| 재시작 후 최종 공인 IP 확인 | `codex-clipboard-aab0a9ad-6805-4002-aa04-b02a220502d7.png` | `2026-12-28 12:13:47 KST` |

사진 파일의 생성 시각은 Windows 임시 폴더에서 확인한 파일 시각이다. 따라서 위 시간은 사진이 대화에 제출된 시각을 기록한 것이며, AWS 리소스의 정확한 API 생성 시각과 동일하다고 단정하지 않는다.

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
| `TerminateInstances` | `2026-12-28T08:45:01+00:00` (실행 증빙 제출 시각: `2026-12-28 17:45:14 KST`) | `f4e80458-40e1-706c-50ef-53d6a3cbce44` |

관련 대화에서는 `aws ec2 terminate-instances --region ap-northeast-2 --instance-ids i-018b46be2cf1f9a9f --query 'TerminatingInstances[0].CurrentState.Name' --output text` 명령을 실행했고, 증빙 화면에 `shutting-down`이 표시되었다. 해당 실행 증빙 파일의 제출 시각은 `2026-12-28 17:45:14 KST`이다. 이어서 `aws ec2 wait instance-terminated ...` 명령을 실행한 증빙은 `2026-12-28 17:45:50 KST`에 제출되었다.

CloudTrail 조회 결과에서 종료 이벤트 시각은 `2026-12-28T08:45:01+00:00`, 사용자 표시는 `f4e80458-40e1-706c-50ef-53d6a3cbce44`, 리소스는 `i-018b46be2cf1f9a9f` (`AWS::EC2::Instance`)로 확인되었다. 실행 증빙 제출 시각과 CloudTrail 이벤트 시각은 서로 다른 값이므로 각각 구분해 기록했다.

종료 이벤트 조회 결과 증빙 파일은 `codex-clipboard-35d0b7d9-e066-4995-b6ce-0f6d26ad500a.png`이며, 파일 생성 시각은 `2026-12-28 21:20:30 KST`이다.

```bash
aws cloudtrail lookup-events --region ap-northeast-2 --lookup-attributes AttributeKey=EventName,AttributeValue=TerminateInstances --max-results 50 --query 'Events[].{Time:EventTime,User:Username,Event:EventName,Resources:Resources}' --output table
```

#### 명령어 상세 설명

- **`aws cloudtrail lookup-events`** — CloudTrail(AWS API 호출 감사 기록 서비스)에서 과거 이벤트를 검색하는 명령이다.
- **`--region ap-northeast-2`** — 서울 리전의 기록만 조회한다.
- **`--lookup-attributes AttributeKey=EventName,AttributeValue=TerminateInstances`** — 검색 필터다. `EventName`(API 이름)이 `TerminateInstances`(인스턴스 종료)인 기록만 찾는다.
- **`--max-results 50`** — 최대 50건까지 결과를 가져온다.
- **`--query 'Events[].{Time:EventTime,User:Username,Event:EventName,Resources:Resources}'`** — 전체 JSON에서 시각(`Time`), 호출자(`User`), API 이름(`Event`), 대상 자원(`Resources`)만 추출한다.
- **`--output table`** — 사람이 읽기 쉬운 표 형태로 출력한다.

#### 출력 해설

출력은 표 형태이며, 각 행이 하나의 종료 이벤트를 나타낸다. `Time` 열의 값은 UTC(세계 표준시)이므로 한국 시간으로 바꾸려면 9시간을 더한다. `User` 열의 세션 식별자가 현재 실습 세션과 일치하는지, `Resources` 열의 인스턴스 ID가 `i-018b46be2cf1f9a9f`인지 대조하면 올바른 인스턴스가 종료되었음을 확인할 수 있다.

## 최종 정리 명령과 결과

```bash
aws ec2 terminate-instances --region ap-northeast-2 --instance-ids i-018b46be2cf1f9a9f --query 'TerminatingInstances[0].CurrentState.Name' --output text
```

#### 명령어 상세 설명

- **`aws ec2 terminate-instances`** — EC2 인스턴스를 영구 삭제하는 명령이다. `stop-instances`(중지)와 달리, 종료된 인스턴스는 복구할 수 없다.
- **`--region ap-northeast-2`** — 서울 리전의 인스턴스를 대상으로 한다.
- **`--instance-ids i-018b46be2cf1f9a9f`** — 삭제할 인스턴스의 고유 ID를 정확히 지정한다. 잘못된 ID를 넣으면 다른 서버가 삭제될 수 있으므로 반드시 확인한다.
- **`--query 'TerminatingInstances[0].CurrentState.Name'`** — 전체 JSON 응답에서 종료 중인 인스턴스의 현재 상태 이름만 추출한다.
- **`--output text`** — 결과를 따옴표 없이 텍스트 한 줄로 출력한다.

#### 출력 해설

- **`shutting-down`** — 인스턴스 종료가 시작되었다는 상태 값이다. AWS가 내부적으로 서버를 끄고 자원을 정리하는 과정이 진행 중이라는 뜻이다. 이 단계에서는 아직 완전히 삭제되지 않았으므로, 다음 `wait` 명령으로 완전 삭제를 기다려야 한다.

```bash
aws ec2 wait instance-terminated --region ap-northeast-2 --instance-ids i-018b46be2cf1f9a9f
```

#### 명령어 상세 설명

- **`aws ec2 wait instance-terminated`** — 인스턴스가 `terminated`(완전 삭제) 상태가 될 때까지 자동으로 주기적으로 확인하며 기다리는 명령이다.
- **`--region ap-northeast-2`** — 서울 리전을 지정한다.
- **`--instance-ids i-018b46be2cf1f9a9f`** — 기다릴 인스턴스의 ID다.

#### 출력 해설

- **(출력 없음)** — 출력 없이 셸 프롬프트(`$`)가 돌아온 것이 정상 성공이다. 이 명령은 내부적으로 `describe-instances`를 반복 호출하며 상태가 `terminated`로 바뀌는 것을 확인한다. 완전 종료가 확인되면 아무것도 출력하지 않고 종료한다. 만약 타임아웃(보통 수 분)되면 오류 메시지가 나온다. 이 명령이 끝난 뒤에 보안 그룹을 삭제해야, 인스턴스가 아직 연결된 상태에서 삭제하려는 `DependencyViolation` 오류를 피할 수 있다.

```bash
aws ec2 delete-security-group --region ap-northeast-2 --group-id sg-0ec692fe736f64810
aws ec2 delete-key-pair --region ap-northeast-2 --key-name practice-key-seoul
rm practice-key-seoul.pem
test -e practice-key-seoul.pem && echo "파일이 남아 있습니다" || echo "파일이 삭제되었습니다"
aws ec2 describe-volumes --region ap-northeast-2 --filters Name=status,Values=available --query 'Volumes[].{VolumeId:VolumeId,Size:Size,State:State}' --output table
```

#### 일괄 정리 명령 상세 설명과 출력 해설

이 블록에는 다섯 명령이 순서대로 들어 있다.

1. **`aws ec2 delete-security-group --region ap-northeast-2 --group-id sg-0ec692fe736f64810`**
   - 실습용 보안 그룹(가상 방화벽)을 삭제하는 명령이다. `--group-id`에 정확한 ID를 넣어야 한다.
   - **출력 `Return: true`** — 삭제가 성공했다는 뜻이다. 만약 인스턴스가 아직 연결되어 있으면 `DependencyViolation` 오류가 나온다.

2. **`aws ec2 delete-key-pair --region ap-northeast-2 --key-name practice-key-seoul`**
   - AWS에 등록된 키 페어(공개 키)를 삭제하는 명령이다. `--key-name`에 키 이름을 넣는다.
   - **출력 `Return: true`** — 공개 키 등록 삭제가 성공했다는 뜻이다. 이 명령은 AWS 서버의 등록만 삭제하며, CloudShell에 저장된 개인 키 파일(`.pem`)은 별도로 삭제해야 한다.

3. **`rm practice-key-seoul.pem`**
   - CloudShell에 남아 있는 개인 키 파일을 삭제하는 Linux 명령이다. `chmod 400`으로 읽기 전용으로 설정했기 때문에 `rm: remove write-protected regular file?`이라는 확인 질문이 나올 수 있다. `y`를 입력하면 삭제된다.
   - **출력** — 확인 질문에 `y`로 답하면 삭제 후 출력이 없다.

4. **`test -e practice-key-seoul.pem && echo "파일이 남아 있습니다" || echo "파일이 삭제되었습니다"`**
   - 파일이 실제로 삭제되었는지 검증하는 안전 확인 명령이다. `test -e`는 파일 존재 여부를 검사하고, `&&`는 파일이 있을 때, `||`는 없을 때 뒤의 메시지를 실행한다.
   - **출력 `파일이 삭제되었습니다`** — `test -e`가 파일이 존재하지 않는다고 판단했기 때문에 `||` 뒤의 메시지가 출력되었다. 개인 키가 완전히 제거되었음을 확인하는 결과다.

5. **`aws ec2 describe-volumes --region ap-northeast-2 --filters Name=status,Values=available --query 'Volumes[].{VolumeId:VolumeId,Size:Size,State:State}' --output table`**
   - 인스턴스에 연결되지 않고 남아 있는 EBS 볼륨을 찾는 명령이다. `available`은 인스턴스에 연결되지 않은 볼륨의 상태이며, 이런 볼륨이 남아 있으면 저장 공간 비용이 계속 발생할 수 있다.
   - **출력 (데이터 행 없음)** — 표의 헤더(`VolumeId`, `Size`, `State`)만 있고 데이터 행이 없다는 것은 미연결 볼륨이 하나도 없다는 뜻이다. 만약 행이 있으면 해당 볼륨의 `VolumeId`를 확인하고 `delete-volume` 명령으로 수동 삭제해야 한다.

따라서 EC2, 실습용 보안 그룹, AWS 키 페어, CloudShell 개인 키 파일을 정리했고 남은 미연결 EBS 볼륨도 확인되지 않았다.

### 자원 표를 채우는 기준과 명령어 목적

자원 표의 식별자는 사람이 기억한 이름이 아니라 AWS가 반환한 ID를 우선한다. EC2는 `i-...`, 보안 그룹은 `sg-...`, 공인 IPv4는 주소 자체가 식별자 역할을 한다. 사진 제출 시각으로 확인할 수 있는 항목은 그 시각을 적고, 사진에도 ID나 생성 시각이 없는 EBS는 `해당 없음`으로 적었다. 이것은 빈칸이 아니라 실제 증빙 범위를 표시한 것이다.

`aws ec2 describe-volumes --filters Name=status,Values=available`는 종료 후에도 연결되지 않은 EBS가 남았는지 확인한다. `available`은 인스턴스에 연결되지 않았지만 저장 공간으로 남아 있을 수 있는 상태이므로 비용 점검에 중요하다. 이번에는 표의 데이터 행이 없어 남은 미연결 볼륨이 없었다.

## 명령어별 목적과 출력 해설

### 종료와 삭제 명령

```bash
aws ec2 terminate-instances --region ap-northeast-2 --instance-ids i-018b46be2cf1f9a9f --query 'TerminatingInstances[0].CurrentState.Name' --output text
```

EC2를 영구 종료하는 명령이다. `--instance-ids`는 삭제 대상을 정확히 지정하고, `--query`는 전체 JSON 대신 현재 상태만 뽑는다. `shutting-down`은 종료 절차가 시작된 상태이며 아직 완전히 끝났다는 뜻은 아니다.

```bash
aws ec2 wait instance-terminated --region ap-northeast-2 --instance-ids i-018b46be2cf1f9a9f
```

AWS가 인스턴스를 실제 `terminated`로 바꿀 때까지 기다린다. 성공해도 출력이 없는 것이 정상이다. 종료가 끝난 뒤에 보안 그룹과 볼륨을 확인해야 연결되어 있어 삭제가 실패하는 상황을 피할 수 있다.

```bash
aws ec2 delete-security-group --region ap-northeast-2 --group-id sg-0ec692fe736f64810
```

실습용 방화벽 규칙 묶음을 삭제한다. `--group-id`는 이름이 아니라 정확한 ID를 사용한다. 결과의 `Return: true`는 삭제 성공이다.

```bash
aws ec2 delete-key-pair --region ap-northeast-2 --key-name practice-key-seoul
```

AWS에 등록된 공개 키를 삭제한다. 키 페어 등록과 CloudShell의 개인 키 파일은 별개의 대상이므로 이 명령만으로 파일이 지워지지는 않는다.

```bash
rm practice-key-seoul.pem
```

CloudShell에 저장된 개인 키 파일을 삭제한다. 실습이 끝난 뒤 비밀 파일을 남겨 두지 않기 위한 명령이다. 쓰기 보호 확인이 나오면 `y`를 입력한다.

```bash
test -e practice-key-seoul.pem && echo "파일이 남아 있습니다" || echo "파일이 삭제되었습니다"
```

파일이 실제로 사라졌는지 검사한다. `test -e`가 파일 존재 여부를 판단하고, `&&`는 파일이 있을 때, `||`는 없을 때 뒤의 메시지를 실행한다. 이번 출력은 `파일이 삭제되었습니다`였다.

```bash
aws ec2 describe-volumes --region ap-northeast-2 --filters Name=status,Values=available --query 'Volumes[].{VolumeId:VolumeId,Size:Size,State:State}' --output table
```

어떤 EC2에도 연결되지 않은 EBS 볼륨을 찾는다. `available` 볼륨은 인스턴스가 없어도 저장 공간 비용이 생길 수 있으므로 정리 후 반드시 확인한다. 출력 행이 없었다는 것은 미연결 볼륨이 발견되지 않았다는 뜻이다.

### CloudTrail 종료 이벤트 조회 명령

```bash
aws cloudtrail lookup-events --region ap-northeast-2 --lookup-attributes AttributeKey=EventName,AttributeValue=TerminateInstances --max-results 5 --query 'Events[].{Time:EventTime,User:Username,Event:EventName}' --output table
```

인스턴스 종료 API 기록을 찾는다. `AttributeValue=TerminateInstances`가 종료 이벤트만 고르고, `--max-results 5`는 최근 최대 5건만, `--query`는 시각·호출자·이벤트 이름만 표시한다. 이 명령은 제출 전 종료 시각과 사용자를 확인하기 위해 실행해야 한다.

명령을 실행한 뒤 표의 `Event`가 `TerminateInstances`인지, `Time`이 실제 종료 시각인지, `User`가 현재 실습 세션인지 확인한다. 출력이 없으면 CloudTrail 이벤트가 아직 반영되지 않았을 수 있으므로 잠시 후 같은 명령을 다시 실행한다. 오류 없이 행이 없는 경우와 `AccessDenied`가 출력되는 경우를 구분해야 한다.
