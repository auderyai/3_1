# 오류 및 조치 기록

이 문서는 AWS(Amazon Web Services) 서울 리전 3-1 실습에서 실제로 확인한 오류와 해결 조치를 기록한다.
시드니 리전의 이전 오류 기록은 제거했다.

## 이 문서에 나오는 약어 설명

이 문서에 등장하는 약어를 정리했다. 클라우드를 처음 접하는 사용자도 이해할 수 있도록 쉽게 풀어 설명한다.

| 약어 | 원래 용어 | 쉬운 설명 |
|---|---|---|
| AI | Artificial Intelligence (인공지능) | 사람처럼 글을 읽고 쓰고 대화할 수 있도록 만든 컴퓨터 프로그램이다. 챗봇이나 번역기가 대표적인 예다. |
| API | Application Programming Interface (응용 프로그램 인터페이스) | 프로그램끼리 정보를 주고받기 위한 약속된 창구다. 정해진 형식으로 요청을 보내면 결과를 돌려준다. |
| ARN | Amazon Resource Name (아마존 자원 이름) | AWS에 있는 모든 자원(서버, 사용자, 정책 등)에 붙는 고유 주소다. 오류 메시지에 나오는 `arn:aws:organizations::...` 형태의 긴 문자열이 ARN이다. 이 주소를 보면 어떤 계정의 어떤 자원에서 문제가 생겼는지 알 수 있다. |
| AWS | Amazon Web Services (아마존 웹 서비스) | 아마존이 운영하는 인터넷 기반 컴퓨팅 대여 서비스다. 서버, 저장 공간, 네트워크를 인터넷으로 빌려 쓸 수 있다. |
| EBS | Elastic Block Store (탄력적 블록 저장소) | EC2 가상 서버에 연결하는 가상 하드 디스크다. 컴퓨터의 SSD 역할을 하며, 서버를 꺼도 데이터가 남아 있다. |
| EC2 | Elastic Compute Cloud (탄력적 컴퓨팅 클라우드) | AWS에서 빌려 쓰는 가상 컴퓨터(서버)다. 인터넷으로 서버를 만들고, 켜고, 끄고, 삭제할 수 있다. |
| IAM | Identity and Access Management (신원 및 접근 관리) | AWS에서 '누가 무엇을 할 수 있는지' 설정하는 서비스다. 사용자마다 접근할 수 있는 서비스와 권한을 정한다. IAM 정책이 충분해도 SCP가 막으면 요청이 거부된다. |
| ID | Identifier (식별자) | 자원을 하나하나 구분하기 위한 고유 번호다. 예: 보안 그룹 `sg-0ec692fe736f64810`. 주민등록번호처럼 같은 값이 둘 없으므로, 명령어에 정확한 ID를 입력해야 올바른 자원을 조작할 수 있다. |
| SCP | Service Control Policy (서비스 제어 정책) | AWS Organizations(여러 AWS 계정을 하나의 조직으로 묶어 관리하는 서비스)에서 조직 전체에 적용하는 최상위 권한 제한 규칙이다. IAM 정책으로 허용해도 SCP가 막으면 실행되지 않는다. 회사 본사에서 내린 '이 건물에는 출입 금지' 명령과 같다. |

## 1. 조직 SCP(Service Control Policy)가 서울 리전을 차단한 오류

```text
AccessDenied ... explicit deny in a service control policy
arn:aws:organizations::085293014868:policy/o-hzuy8iefpn/service_control_policy/p-h5h1jq2z
```

#### 오류 메시지 한 줄씩 해설

- **`AccessDenied ... explicit deny in a service control policy`** — `AccessDenied`는 '접근 거부'를 알리는 AWS 오류 코드다. `explicit deny`는 '명시적 거부'로, 정책이 직접 "이 요청은 차단한다"고 선언한 것이다. `in a service control policy`는 거부의 원인이 IAM 정책이 아니라 SCP(조직 수준 최상위 정책)임을 알려 준다. 즉, 개별 사용자 권한을 아무리 추가해도 이 오류는 해결되지 않는다.
- **`arn:aws:organizations::085293014868:policy/o-hzuy8iefpn/service_control_policy/p-h5h1jq2z`** — 거부를 일으킨 정책의 ARN(고유 주소)이다.
  - `arn:aws:organizations` — AWS Organizations 서비스의 자원임을 나타낸다.
  - `085293014868` — 이 SCP가 속한 조직 관리 계정 번호다. 실습 계정(`161987605390`)이 아니라 관리 계정에서 수정해야 하므로 이 번호가 중요하다.
  - `o-hzuy8iefpn` — 조직의 고유 ID다.
  - `service_control_policy` — 자원 유형이 SCP임을 명시한다.
  - `p-h5h1jq2z` — 해당 SCP 정책의 고유 ID다. 관리 계정에서 이 ID에 해당하는 정책을 찾아 수정해야 한다.

IAM(Identity and Access Management)에 필요한 권한이 있어도 AWS Organizations의 SCP(Service Control Policy)가 요청을 명시적으로 거부하면 작업할 수 없다. 기존 허용 목록에 `ap-northeast-2`가 없어 서울 리전의 CloudShell과 EC2 API가 차단되었다.

관리 계정에서 `AdvancedModeRegionRestrictionSecurityControlPolicy`의 `RegionFloor` 허용 목록에 `ap-northeast-2`를 추가하고 저장했다. 새 계정에 다시 로그인한 뒤 CloudShell과 EC2 조회가 정상 동작했다.

### 조치의 목적

SCP는 IAM 권한보다 상위에서 조직 전체 요청을 제한한다. 따라서 새 IAM 정책을 계속 추가하는 것으로는 해결되지 않는다. `ap-northeast-2`를 허용 목록에 넣은 이유는 모든 실습 자원을 서울 리전에 만들기 위해서다. 정책 저장 후 같은 리전에서 다시 조회해 오류가 사라졌는지 확인한 것이 조치 검증이다.

## 2. 보안 그룹 ID(Identifier, 식별자)를 잘못 입력한 오류

```text
An error occurred (InvalidGroup.NotFound) when calling the AuthorizeSecurityGroupIngress operation:
The security group 'sg-0d692fe7376f64810' does not exist
```

#### 오류 메시지 한 줄씩 해설

- **`An error occurred (InvalidGroup.NotFound) when calling the AuthorizeSecurityGroupIngress operation:`** — AWS CLI가 오류를 보고하는 표준 형식이다.
  - `An error occurred` — 오류가 발생했음을 알린다.
  - `(InvalidGroup.NotFound)` — 오류 코드다. `InvalidGroup`은 보안 그룹 관련 오류이고, `NotFound`는 해당 ID의 보안 그룹을 찾을 수 없다는 뜻이다.
  - `AuthorizeSecurityGroupIngress` — 오류가 발생한 API 동작 이름이다. 이 동작은 보안 그룹에 인바운드(외부에서 들어오는) 규칙을 추가하는 것이다.
- **`The security group 'sg-0d692fe7376f64810' does not exist`** — 구체적인 오류 내용이다. 입력한 ID `sg-0d692fe7376f64810`에 해당하는 보안 그룹이 존재하지 않는다는 뜻이다. 실제 ID는 `sg-0ec692fe736f64810`이었으나, 화면에서 ID를 옮겨 적는 과정에서 숫자와 문자 순서가 바뀌어 틀린 ID가 입력된 것이다(`0d6` vs `0ec6`, `7376` vs `736`). 이처럼 긴 ID는 수동 입력 시 오타가 발생하기 쉬우므로, 조회 명령으로 ID를 변수에 저장하여 사용하는 것이 안전하다.

화면에서 ID를 옮겨 적는 과정에서 실제 ID와 다른 값이 입력된 오류다. 다음 조회로 이름에 대응하는 실제 ID를 확인했다.

```bash
aws ec2 describe-security-groups --region ap-northeast-2 --filters Name=group-name,Values=3-1-practice-sg --query 'SecurityGroups[].GroupId' --output text
```

실제 ID `sg-0ec692fe736f64810`을 확인한 뒤 `GROUP_ID` 변수에 저장하여 SSH 규칙을 다시 추가했다.

### 명령어 상세 설명

- **`aws ec2 describe-security-groups`** — 보안 그룹 목록을 조회하는 읽기 전용 명령이다. 자원을 만들거나 삭제하지 않는다.
- **`--region ap-northeast-2`** — 서울 리전의 보안 그룹만 검색한다.
- **`--filters Name=group-name,Values=3-1-practice-sg`** — 필터 조건이다. `group-name`(보안 그룹 이름)이 `3-1-practice-sg`인 것만 찾는다. 이름은 사람이 기억하기 쉬우므로 ID 대신 이름으로 검색한다.
- **`--query 'SecurityGroups[].GroupId'`** — 전체 JSON 응답에서 `GroupId`(보안 그룹 고유 ID)만 추출한다. 나머지 정보(설명, 규칙 목록 등)는 생략된다.
- **`--output text`** — 결과를 따옴표 없는 텍스트 한 줄로 출력한다. 복사하거나 변수에 저장하기 쉬운 형식이다.

#### 출력 해설

- **`sg-0ec692fe736f64810`** — 이름 `3-1-practice-sg`에 해당하는 실제 보안 그룹 ID다. 이전에 잘못 입력한 `sg-0d692fe7376f64810`과 비교하면 문자 순서가 다르다. 이 올바른 ID를 `GROUP_ID` 셸 변수에 저장해(`GROUP_ID=sg-0ec692fe736f64810`) 이후 명령에서 변수를 참조하면 오타를 방지할 수 있다.

## 3. 키 페어 목록이 비어 있었던 상황

```bash
aws ec2 describe-key-pairs --region ap-northeast-2 --query 'KeyPairs[].KeyName' --output table
```

#### 명령어 상세 설명

- **`aws ec2 describe-key-pairs`** — 서울 리전에 등록된 키 페어 목록을 조회하는 읽기 전용 명령이다. 키를 만들거나 삭제하지 않는다.
- **`--region ap-northeast-2`** — 서울 리전만 대상으로 한다.
- **`--query 'KeyPairs[].KeyName'`** — 전체 JSON에서 키 이름(`KeyName`)만 추출한다.
- **`--output table`** — 결과를 표 형태로 출력한다.

#### 출력 해설

- **(오류 없이 데이터 행 없음)** — 표의 열 머리글만 나오고 데이터 행이 없다는 것은 조회가 성공했지만 서울 리전에 등록된 키 페어가 0개라는 뜻이다. 이것은 명령 실패가 아니다. 명령이 실패했다면 `AccessDenied`(권한 부족) 또는 `InvalidParameterValue`(잘못된 값) 같은 오류 메시지가 출력된다. 데이터 행이 없음을 확인했으므로 같은 이름의 키가 이미 존재하는 `InvalidKeyPair.Duplicate` 오류 없이 새 키 페어를 안전하게 생성할 수 있다.

새 키 페어 `practice-key-seoul`을 생성하고 개인 키를 CloudShell 파일로 저장했다.

## 4. 조회 결과가 비어 있었던 상황

EC2(Elastic Compute Cloud)가 아직 없을 때 `describe-instances` 결과가 비어 있었고, 정리 후 `available` EBS(Elastic Block Store) 볼륨 조회도 비어 있었다. 오류 문구 없이 셸 프롬프트가 돌아오면 조회 대상이 0개일 수 있다. `AccessDenied`나 `Invalid...` 오류가 있는지 함께 확인해야 한다.

### 출력이 비어 있을 때 판단하는 방법

AWS CLI `describe` 명령의 출력이 비어 있을 때, 세 가지 경우를 구분해야 한다.

1. **데이터 행 없음 + 오류 메시지 없음** — 조회가 성공했지만 조건에 맞는 자원이 0개인 것이다. 예를 들어 인스턴스를 만들기 전에 `describe-instances`를 실행하면 이 결과가 나온다. 정상적인 상황이다.
2. **`AccessDenied` 오류** — 현재 사용자에게 이 명령을 실행할 IAM 권한이 없거나, SCP가 차단하고 있다는 뜻이다. 자원이 있어도 볼 수 없는 것이므로 '0개'라고 판단하면 안 된다.
3. **`Invalid...` 오류 (예: `InvalidParameterValue`, `InvalidInstanceID.NotFound`)** — 명령에 넣은 값(ID, 리전 이름 등)이 틀렸다는 뜻이다. 값을 수정해서 다시 실행해야 한다.

### 명령어 상세 설명

- **`describe-instances`** — 현재 리전의 EC2 인스턴스 목록과 상태를 조회한다. `--filters`로 특정 상태나 태그의 인스턴스만 찾을 수 있다.
- **`describe-volumes --filters Name=status,Values=available`** — 인스턴스에 연결되지 않은(`available` 상태) EBS 볼륨을 찾는다. `--query 'Volumes[].{VolumeId:VolumeId,Size:Size,State:State}'`로 볼륨 ID, 크기(GB), 상태만 추출한다.
- 두 명령 모두 `describe`(읽기)이므로 자원을 만들거나 삭제하지 않는다. `--output table`은 사람이 읽기 쉬운 표 형태로 출력한다.

## 5. 개인 키 삭제 확인 질문

```text
rm: remove write-protected regular file 'practice-key-seoul.pem'?
```

#### 확인 질문 메시지 해설

- **`rm: remove write-protected regular file 'practice-key-seoul.pem'?`** — 이 메시지는 `rm`(파일 삭제) 명령이 출력한 확인 질문이다.
  - `rm` — 파일을 삭제하는 Linux 명령이다.
  - `remove write-protected regular file` — '쓰기 보호된 일반 파일을 삭제하겠느냐'는 질문이다. `chmod 400`으로 읽기 전용으로 설정했기 때문에 `rm`이 자동으로 삭제하지 않고 사용자에게 확인을 요청한 것이다.
  - `'practice-key-seoul.pem'` — 삭제 대상 파일 이름이다. `.pem`은 개인 키 파일의 확장자다.
  - `?` — 여기서 `y`(예)를 입력하고 Enter를 누르면 삭제되고, `n`(아니오)을 입력하면 삭제가 취소된다.

키 파일을 더 이상 사용할 필요가 없으므로 `y`와 Enter를 입력해 삭제했다.

```bash
test -e practice-key-seoul.pem && echo "파일이 남아 있습니다" || echo "파일이 삭제되었습니다"
```

### 명령어 상세 설명

- **`test -e practice-key-seoul.pem`** — `test`는 조건을 검사하는 Linux 명령이며, `-e`는 '파일이 존재하는지' 확인하는 옵션이다. 파일이 있으면 검사 결과가 '참(성공)'이 되고, 없으면 '거짓(실패)'이 된다.
- **`&&`** — '앞의 명령이 성공했으면 뒤의 명령을 실행하라'는 연결자다. 즉, 파일이 존재하면 `echo "파일이 남아 있습니다"`를 실행한다.
- **`||`** — '앞의 명령이 실패했으면 뒤의 명령을 실행하라'는 연결자다. 즉, 파일이 존재하지 않으면 `echo "파일이 삭제되었습니다"`를 실행한다.
- **`echo`** — 뒤에 오는 문자열을 화면에 출력하는 명령이다.

이 세 부분을 하나로 합치면: '파일이 있으면 남아 있다고 알려 주고, 없으면 삭제되었다고 알려 줘라'는 뜻이다.

```text
파일이 삭제되었습니다
```

#### 출력 해설

- **`파일이 삭제되었습니다`** — `test -e`가 파일이 존재하지 않는다고 판단했기 때문에 `||` 뒤의 메시지가 출력된 것이다. 이 결과는 `rm` 명령으로 개인 키 파일이 완전히 삭제되었음을 확인하는 안전 검증이다. 만약 `파일이 남아 있습니다`가 출력되었다면 `rm`이 실패한 것이므로 다시 삭제를 시도해야 한다.

## 6. AI(Artificial Intelligence) API(Application Programming Interface) 기록의 증빙 구분

새 계정 서울 실습에서 AI API 호출의 실제 출력 원문은 제공된 기록에 없다. 이전 시드니 리전의 API 응답을 서울 실습 결과로 복사하지 않았다. 따라서 API 오류나 응답을 임의로 만들지 않고, 새 계정에서 실제 호출한 출력이 생긴 뒤 이 파일에 추가해야 한다.

## 7. 오류 기록에 나온 명령어의 목적

### 보안 그룹 ID 재조회

```bash
aws ec2 describe-security-groups --region ap-northeast-2 --filters Name=group-name,Values=3-1-practice-sg --query 'SecurityGroups[].GroupId' --output text
```

잘못 입력한 보안 그룹 ID 대신 이름으로 실제 ID를 찾는 명령이다. `--filters`는 이름이 일치하는 그룹만 찾고, `--query`는 ID만 추출하며, `--output text`는 복사하기 쉬운 한 줄로 출력한다. 이 결과로 `sg-0ec692fe736f64810`을 확인했다.

### 키 페어가 있는지 확인

```bash
aws ec2 describe-key-pairs --region ap-northeast-2 --query 'KeyPairs[].KeyName' --output table
```

서울 리전에 등록된 키 이름을 조회한다. 결과가 비어 있고 오류가 없다면 명령 실패가 아니라 기존 키가 0개인 상황이다. 그래서 `create-key-pair`로 새 키를 만들었다.

### 정리 후 EBS 확인

```bash
aws ec2 describe-volumes --region ap-northeast-2 --filters Name=status,Values=available --query 'Volumes[].{VolumeId:VolumeId,Size:Size,State:State}' --output table
```

종료된 인스턴스와 연결이 끊긴 채 남은 볼륨을 찾는다. `VolumeId`는 삭제 대상 식별자, `Size`는 저장 용량, `State`는 현재 상태다. 출력 데이터 행이 없으면 미연결 볼륨이 없는 것이고, 오류가 있으면 권한·리전·문법 문제를 별도로 해결해야 한다.

### 개인 키 파일 존재 여부 확인

```bash
test -e practice-key-seoul.pem && echo "파일이 남아 있습니다" || echo "파일이 삭제되었습니다"
```

`test -e`는 파일이 있는지 검사한다. 파일이 있으면 `&&` 뒤 메시지가 나오고, 없으면 `||` 뒤 메시지가 나온다. 삭제 후 `파일이 삭제되었습니다`가 출력되어 개인 키가 남아 있지 않음을 확인했다.
