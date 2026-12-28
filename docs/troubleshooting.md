# 오류 및 조치 기록

이 문서는 AWS 서울 리전 3-1 실습에서 실제로 확인한 오류와 해결 조치를 기록한다.
시드니 리전의 이전 오류 기록은 제거했다.

## 1. 조직 SCP가 서울 리전을 차단한 오류

```text
AccessDenied ... explicit deny in a service control policy
arn:aws:organizations::085293014868:policy/o-hzuy8iefpn/service_control_policy/p-h5h1jq2z
```

IAM에 필요한 권한이 있어도 AWS Organizations의 SCP가 요청을 명시적으로 거부하면 작업할 수 없다. 기존 허용 목록에 `ap-northeast-2`가 없어 서울 리전의 CloudShell과 EC2 API가 차단되었다.

관리 계정에서 `AdvancedModeRegionRestrictionSecurityControlPolicy`의 `RegionFloor` 허용 목록에 `ap-northeast-2`를 추가하고 저장했다. 새 계정에 다시 로그인한 뒤 CloudShell과 EC2 조회가 정상 동작했다.

### 조치의 목적

SCP는 IAM 권한보다 상위에서 조직 전체 요청을 제한한다. 따라서 새 IAM 정책을 계속 추가하는 것으로는 해결되지 않는다. `ap-northeast-2`를 허용 목록에 넣은 이유는 모든 실습 자원을 서울 리전에 만들기 위해서다. 정책 저장 후 같은 리전에서 다시 조회해 오류가 사라졌는지 확인한 것이 조치 검증이다.

## 2. 보안 그룹 ID를 잘못 입력한 오류

```text
An error occurred (InvalidGroup.NotFound) when calling the AuthorizeSecurityGroupIngress operation:
The security group 'sg-0d692fe7376f64810' does not exist
```

화면에서 ID를 옮겨 적는 과정에서 실제 ID와 다른 값이 입력된 오류다. 다음 조회로 이름에 대응하는 실제 ID를 확인했다.

```bash
aws ec2 describe-security-groups --region ap-northeast-2 --filters Name=group-name,Values=3-1-practice-sg --query 'SecurityGroups[].GroupId' --output text
```

실제 ID `sg-0ec692fe736f64810`을 확인한 뒤 `GROUP_ID` 변수에 저장하여 SSH 규칙을 다시 추가했다.

### 명령어 풀이

`aws ec2 describe-security-groups`는 보안 그룹을 조회하고, `--filters Name=group-name,Values=...`는 사람이 기억하기 쉬운 이름으로 대상을 좁힌다. `--query 'SecurityGroups[].GroupId'`는 ID만 선택하고 `--output text`는 복사하기 쉬운 일반 텍스트로 출력한다. 이 조회를 먼저 한 이유는 잘못된 ID로 다시 규칙을 추가하는 일을 막기 위해서다.

## 3. 키 페어 목록이 비어 있었던 상황

```bash
aws ec2 describe-key-pairs --region ap-northeast-2 --query 'KeyPairs[].KeyName' --output table
```

오류 없이 데이터 행이 없었다. 명령 실패가 아니라 서울 리전에 기존 키 페어가 없다는 뜻이다. 새 키 페어 `practice-key-seoul`을 생성하고 개인 키를 CloudShell 파일로 저장했다.

### 명령어 풀이

`describe-key-pairs`는 키를 삭제하거나 만들지 않는 읽기 전용 명령이다. 표의 헤더만 있고 데이터 행이 없으면 조회 성공 후 결과가 0개인 것이다. 이 결과를 확인한 뒤에만 `create-key-pair`를 실행해야 이미 같은 이름의 키가 있다는 `InvalidKeyPair.Duplicate` 오류를 피할 수 있다.

## 4. 조회 결과가 비어 있었던 상황

EC2가 아직 없을 때 `describe-instances` 결과가 비어 있었고, 정리 후 `available` EBS 볼륨 조회도 비어 있었다. 오류 문구 없이 셸 프롬프트가 돌아오면 조회 대상이 0개일 수 있다. `AccessDenied`나 `Invalid...` 오류가 있는지 함께 확인해야 한다.

### 명령어 풀이

`describe-instances`와 `describe-volumes`의 `describe`는 현재 상태를 읽는 동사다. `--filters`는 조회 범위를 좁히고, `--query`는 필요한 열만 뽑으며, `--output table`은 표로 표시한다. 데이터가 없다는 결과는 `0개`이고, 오류 메시지가 있다는 결과는 권한·리전·식별자 문제이므로 서로 다르게 처리해야 한다.

## 5. 개인 키 삭제 확인 질문

```text
rm: remove write-protected regular file 'practice-key-seoul.pem'?
```

`chmod 400`으로 쓰기 권한을 제거했기 때문에 `rm`이 확인을 요청했다. 키 파일을 더 이상 사용할 필요가 없으므로 `y`와 Enter를 입력해 삭제했다.

```bash
test -e practice-key-seoul.pem && echo "파일이 남아 있습니다" || echo "파일이 삭제되었습니다"
```

### 명령어 풀이

`rm`은 파일을 삭제하는 명령이며, 개인 키를 더 이상 사용할 필요가 없을 때만 실행한다. `test -e`는 삭제 후 파일 존재 여부를 확인하는 안전 검증이다. `&&`는 앞의 검사가 성공했을 때, `||`는 실패했을 때 실행하므로 파일이 남았는지 초보자도 메시지로 알 수 있다.

```text
파일이 삭제되었습니다
```

## 6. AI API 기록의 증빙 구분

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
