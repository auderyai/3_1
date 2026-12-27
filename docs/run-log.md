# 클라우드 인스턴스 및 AI API 실행 기록

## 1. 실습 범위와 환경 차이

| 항목 | 실제 진행 내용 |
| --- | --- |
| AWS 계정 환경 | AWS New Project 무료 플랜 |
| AWS 계정 ID | `594069950341` |
| 실제 사용 리전 | `ap-southeast-2` (시드니) |
| 원래 요구 리전 | `ap-northeast-2` (서울) |
| 리전 변경 사유 | 현재 무료 New Project 계정에서 서울 리전을 사용할 수 없음 |
| IAM 콘솔 로그인 | 미완료. SCP가 `iam:CreateLoginProfile`을 명시적으로 거부함 |

서울 리전과 IAM 사용자 콘솔 로그인은 원래 미션 요구사항이지만, 현재 계정 환경의 제한으로 수행하지 못했다. 나머지 EC2 실습은 현재 프로젝트 역할로 진행한다.

## 2. 현재 계정 확인

```bash
aws sts get-caller-identity
```

실제 출력:

```json
{
    "UserId": "AROAYUUKUB6C3QDKA2QJZ:f4e80458-40e1-706c-50ef-53d6a3cbce44",
    "Account": "594069950341",
    "Arn": "arn:aws:sts::594069950341:assumed-role/AccountFullAccessRole/f4e80458-40e1-706c-50ef-53d6a3cbce44"
}
```

이 결과는 IAM 사용자가 아니라 현재 프로젝트 역할의 ARN이다.

## 3. IAM 사용자 생성 시도

```text
사용자 이름: practice_user
사용자 ARN: arn:aws:iam::594069950341:user/practice_user
생성 시각: 2026-12-26 14:50 (UTC+09:00)
```

연결한 정책:

```text
AmazonEC2FullAccess
AWSCloudShellFullAccess
AWSCloudTrail_ReadOnlyAccess
```

콘솔 로그인 프로필 생성 시 다음 SCP 거부가 발생했다.

```text
AccessDenied when calling the CreateLoginProfile operation:
User: arn:aws:sts::594069950341:assumed-role/AccountFullAccessRole/...
is not authorized to perform: iam:CreateLoginProfile on resource: user practice_user
with an explicit deny in a service control policy
```

따라서 IAM 사용자 콘솔 로그인은 이번 진행에서 제외했다. 액세스 키는 생성하지 않았다.

## 4. EC2 인스턴스 생성

| 항목 | 값 |
| --- | --- |
| 이름 | `cloud-ai-practice` |
| 인스턴스 ID | `i-066a8f9b18c03f532` |
| 리전 | `ap-southeast-2` |
| 가용 영역 | `ap-southeast-2b` |
| AMI | Ubuntu Server 26.04 LTS |
| AMI ID | `ami-051e7e5ff9c53105f` |
| 인스턴스 유형 | `t3.micro` |
| 인스턴스 수 | 1 |
| 키페어 | `practice-key` |
| 키 파일 보관 위치 | `C:\\cdsy\\3_1\\practice-key.pem` |
| VPC ID | `vpc-0601ee647047982d4` |
| 서브넷 ID | `subnet-06e6d7e8d3434d146` |
| 프라이빗 IPv4 | `172.31.32.55` |
| 공인 IPv4 | `3.24.177.153` |
| 퍼블릭 DNS | `ec2-3-24-177-153.ap-southeast-2.compute.amazonaws.com` |
| EBS 루트 볼륨 | 8 GiB, gp3 |
| 생성 시각 | 2026-12-26 16:16:55 (UTC+09:00) |

### 보안 그룹

```text
보안 그룹 이름: cloud-ai-sg
SSH TCP 22: 58.29.136.19/32
SSH TCP 22: 현재 IPv6 주소 /32
HTTP TCP 80: 외부 허용하지 않음
HTTPS TCP 443: 외부 허용하지 않음
```

보안 그룹 ID와 EBS 볼륨 ID는 이후 상세 화면에서 보완한다.

## 5. 키 파일 권한 확인

키 파일은 저장소에 포함하지 않는다. 파일은 로컬 `C:\\cdsy\\3_1\\practice-key.pem`에만 보관한다.

```powershell
icacls .\practice-key.pem /inheritance:r
icacls .\practice-key.pem /grant:r "${env:USERNAME}:R"
icacls .\practice-key.pem /remove:g "*S-1-5-21-2066084401-72358471-349717972"
icacls .\practice-key.pem
```

최종 권한 출력:

```text
.\practice-key.pem PLATINUM\PLATINUM:(R)
```

## 6. SSH 원격 접속

```powershell
ssh -i .\practice-key.pem ubuntu@3.24.177.153
```

최초 접속 시 호스트 지문 확인 후 `yes`를 입력했다.

```text
The authenticity of host '3.24.177.153 (3.24.177.153)' can't be established.
ED25519 key fingerprint is SHA256:HwAADqQYnIy2+0yfUAxnelZKRgICzEBvKlc+hGwOq5Q.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '3.24.177.153' (ED25519) to the list of known hosts.
```

인스턴스 내부에서 실행한 확인 명령:

```bash
hostname
whoami
pwd
```

실제 출력:

```text
ip-172-31-32-55
ubuntu
/home/ubuntu
```

## 7. 웹 서버 실행

Ubuntu 인스턴스에서 Nginx를 설치하고 시작했다.

```bash
sudo apt update
sudo apt install -y nginx
sudo systemctl enable --now nginx
echo 'Cloud workspace is running.' | sudo tee /var/www/html/index.html
curl -i http://localhost
```

실제 실행 출력:

```text
ubuntu@ip-172-31-32-55:~$ sudo apt update
Hit:1 http://ap-southeast-2.ec2.archive.ubuntu.com/ubuntu resolute InRelease
Get:2 http://ap-southeast-2.ec2.archive.ubuntu.com/ubuntu resolute-updates InRelease [137 kB]
Get:3 http://ap-southeast-2.ec2.archive.ubuntu.com/ubuntu resolute-backports InRelease [137 kB]
...
Fetched 34.8 MB in 8s (4298 kB/s)
14 packages can be upgraded. Run 'apt list --upgradable' to see them.

ubuntu@ip-172-31-32-55:~$ sudo apt install -y nginx
Installing:
  nginx

Installing dependencies:
  nginx-common

Summary:
  Upgrading: 0, Installing: 2, Removing: 0, Not Upgrading: 14
  Download size: 670 kB
  Space needed: 1884 kB / 4703 MB available

Setting up nginx-common (1.28.3-2ubuntu1.16) ...
Setting up nginx (1.28.3-2ubuntu1.16) ...

ubuntu@ip-172-31-32-55:~$ sudo systemctl enable --now nginx
Synchronizing state of nginx.service with SysV service script with /usr/lib/systemd/systemd-sysv-install.
Executing: /usr/lib/systemd/systemd-sysv-install enable nginx

ubuntu@ip-172-31-32-55:~$ echo 'Cloud workspace is running.' | sudo tee /var/www/html/index.html
Cloud workspace is running.

ubuntu@ip-172-31-32-55:~$ curl -i http://localhost
HTTP/1.1 200 OK
Server: nginx/1.28.3 (Ubuntu)
Date: Sat, 26 Dec 2026 07:48:29 GMT
Content-Type: text/html
Content-Length: 28
Last-Modified: Sat, 26 Dec 2026 07:48:10 GMT
Connection: keep-alive
ETag: "6b2f713a-1c"
Accept-Ranges: bytes

Cloud workspace is running.
```

`curl -i http://localhost`에서 `HTTP/1.1 200 OK`를 확인했다.

### 첨부된 전체 실행 출력 원문

```text
ubuntu@ip-172-31-32-55:~$ sudo apt update
Hit:1 http://ap-southeast-2.ec2.archive.ubuntu.com/ubuntu resolute InRelease
Get:2 http://ap-southeast-2.ec2.archive.ubuntu.com/ubuntu resolute-updates InRelease [137 kB]
Get:3 http://ap-southeast-2.ec2.archive.ubuntu.com/ubuntu resolute-backports InRelease [137 kB]
Get:4 http://ap-southeast-2.ec2.archive.ubuntu.com/ubuntu resolute/universe amd64v3 Packages [16.3 MB]
Get:5 http://ap-southeast-2.ec2.archive.ubuntu.com/ubuntu resolute/universe Translation-en [6329 kB]
Get:6 http://ap-southeast-2.ec2.archive.ubuntu.com/ubuntu resolute/universe amd64 Components [4556 kB]
Get:7 http://ap-southeast-2.ec2.archive.ubuntu.com/ubuntu resolute/universe amd64 c-n-f Metadata [313 kB]
Get:8 http://ap-southeast-2.ec2.archive.ubuntu.com/ubuntu resolute/multiverse amd64v3 Packages [291 kB]
Get:9 http://security.ubuntu.com/ubuntu resolute-security InRelease [137 kB]
Get:10 http://ap-southeast-2.ec2.archive.ubuntu.com/ubuntu resolute/multiverse Translation-en [127 kB]
Get:11 http://ap-southeast-2.ec2.archive.ubuntu.com/ubuntu resolute/multiverse amd64 Components [50.0 kB]
Get:12 http://ap-southeast-2.ec2.archive.ubuntu.com/ubuntu resolute/multiverse amd64 c-n-f Metadata [8276 B]
Get:13 http://ap-southeast-2.ec2.archive.ubuntu.com/ubuntu resolute-updates/main amd64v3 Packages [1091 kB]
Get:14 http://ap-southeast-2.ec2.archive.ubuntu.com/ubuntu resolute-updates/main Translation-en [238 kB]
Get:15 http://ap-southeast-2.ec2.archive.ubuntu.com/ubuntu resolute-updates/main amd64 Components [110 kB]
Get:16 http://ap-southeast-2.ec2.archive.ubuntu.com/ubuntu resolute-updates/universe amd64v3 Packages [818 kB]
Get:17 http://ap-southeast-2.ec2.archive.ubuntu.com/ubuntu resolute-updates/universe Translation-en [186 kB]
Get:18 http://ap-southeast-2.ec2.archive.ubuntu.com/ubuntu resolute-updates/universe amd64 Components [208 kB]
Get:19 http://ap-southeast-2.ec2.archive.ubuntu.com/ubuntu resolute-updates/universe amd64 c-n-f Metadata [4704 B]
Get:20 http://ap-southeast-2.ec2.archive.ubuntu.com/ubuntu resolute-updates/restricted amd64v3 Packages [790 kB]
Get:21 http://ap-southeast-2.ec2.archive.ubuntu.com/ubuntu resolute-updates/restricted Translation-en [167 kB]
Get:22 http://ap-southeast-2.ec2.archive.ubuntu.com/ubuntu resolute-updates/multiverse amd64v3 Packages [34.5 kB]
Get:23 http://ap-southeast-2.ec2.archive.ubuntu.com/ubuntu resolute-updates/multiverse Translation-en [6780 B]
Get:24 http://ap-southeast-2.ec2.archive.ubuntu.com/ubuntu resolute-updates/multiverse amd64 Components [216 B]
Get:25 http://ap-southeast-2.ec2.archive.ubuntu.com/ubuntu resolute-updates/multiverse amd64 c-n-f Metadata [256 B]
Get:26 http://ap-southeast-2.ec2.archive.ubuntu.com/ubuntu resolute-backports/main amd64 Components [212 B]
Get:27 http://ap-southeast-2.ec2.archive.ubuntu.com/ubuntu resolute-backports/main amd64 c-n-f Metadata [112 B]
Get:28 http://ap-southeast-2.ec2.archive.ubuntu.com/ubuntu resolute-backports/universe amd64v3 Packages [3144 B]
Get:29 http://ap-southeast-2.ec2.archive.ubuntu.com/ubuntu resolute-backports/universe Translation-en [7988 B]
Get:30 http://ap-southeast-2.ec2.archive.ubuntu.com/ubuntu resolute-backports/universe amd64 Components [1060 B]
Get:31 http://ap-southeast-2.ec2.archive.ubuntu.com/ubuntu resolute-backports/universe amd64 c-n-f Metadata [116 B]
Get:32 http://ap-southeast-2.ec2.archive.ubuntu.com/ubuntu resolute-backports/restricted amd64 Components [216 B]
Get:33 http://ap-southeast-2.ec2.archive.ubuntu.com/ubuntu resolute-backports/restricted amd64 c-n-f Metadata [120 B]
Get:34 http://ap-southeast-2.ec2.archive.ubuntu.com/ubuntu resolute-backports/multiverse amd64 Components [216 B]
Get:35 http://ap-southeast-2.ec2.archive.ubuntu.com/ubuntu resolute-backports/multiverse amd64 c-n-f Metadata [120 B]
Get:36 http://security.ubuntu.com/ubuntu resolute-security/main amd64v3 Packages [873 kB]
Get:37 http://security.ubuntu.com/ubuntu resolute-security/main Translation-en [192 kB]
Get:38 http://security.ubuntu.com/ubuntu resolute-security/main amd64 Components [46.6 kB]
Get:39 http://security.ubuntu.com/ubuntu resolute-security/universe amd64v3 Packages [628 kB]
Get:40 http://security.ubuntu.com/ubuntu resolute-security/universe Translation-en [127 kB]
Get:41 http://security.ubuntu.com/ubuntu resolute-security/universe amd64 Components [62.6 kB]
Get:42 http://security.ubuntu.com/ubuntu resolute-security/universe amd64 c-n-f Metadata [3552 B]
Get:43 http://security.ubuntu.com/ubuntu resolute-security/restricted amd64v3 Packages [692 kB]
Get:44 http://security.ubuntu.com/ubuntu resolute-security/restricted Translation-en [148 kB]
Get:45 http://security.ubuntu.com/ubuntu resolute-security/multiverse amd64v3 Packages [44.6 kB]
Get:46 http://security.ubuntu.com/ubuntu resolute-security/multiverse Translation-en [8320 B]
Get:47 http://security.ubuntu.com/ubuntu resolute-security/multiverse amd64 Components [212 B]
Get:48 http://security.ubuntu.com/ubuntu resolute-security/multiverse amd64 c-n-f Metadata [120 B]
Fetched 34.8 MB in 8s (4298 kB/s)
14 packages can be upgraded. Run 'apt list --upgradable' to see them.
ubuntu@ip-172-31-32-55:~$ sudo apt install -y nginx
Installing:
  nginx

Installing dependencies:
  nginx-common

Suggested packages:
  fcgiwrap  nginx-doc  ssl-cert

Summary:
  Upgrading: 0, Installing: 2, Removing: 0, Not Upgrading: 14
  Download size: 670 kB
  Space needed: 1884 kB / 4703 MB available

Get:1 http://ap-southeast-2.ec2.archive.ubuntu.com/ubuntu resolute-updates/main amd64v3 nginx-common all 1.28.3-2ubuntu1.16 [39.4 kB]
Get:2 http://ap-southeast-2.ec2.archive.ubuntu.com/ubuntu resolute-updates/main amd64v3 nginx amd64 1.28.3-2ubuntu1.16 [631 kB]
Fetched 670 kB in 0s (14.8 MB/s)
Preconfiguring packages ...
Selecting previously unselected package nginx-common.
(Reading database ... 85350 files and directories currently installed.)
Preparing to unpack .../nginx-common_1.28.3-2ubuntu1.16_all.deb ...
Unpacking nginx-common (1.28.3-2ubuntu1.16) ...
Selecting previously unselected package nginx.
Preparing to unpack .../nginx_1.28.3-2ubuntu1.16_amd64.deb ...
Unpacking nginx (1.28.3-2ubuntu1.16) ...
Setting up nginx-common (1.28.3-2ubuntu1.16) ...
Created symlink '/etc/systemd/system/multi-user.target.wants/nginx.service' → '/usr/lib/systemd/system/nginx.service'.
Setting up nginx (1.28.3-2ubuntu1.16) ...
 * Upgrading binary nginx [ OK ]
Processing triggers for man-db (2.13.1-1build1) ...
Processing triggers for ufw (0.36.2-9build1) ...
Scanning processes...
Scanning linux images...

Running kernel seems to be up-to-date.

No services need to be restarted.

No containers need to be restarted.

No user sessions are running outdated binaries.

No VM guests are running outdated hypervisor binaries on this host.
ubuntu@ip-172-31-32-55:~$ sudo systemctl enable --now nginx
Synchronizing state of nginx.service with SysV service script with /usr/lib/systemd/systemd-sysv-install.
Executing: /usr/lib/systemd/systemd-sysv-install enable nginx
ubuntu@ip-172-31-32-55:~$ echo 'Cloud workspace is running.' | sudo tee /var/www/html/index.html
Cloud workspace is running.
ubuntu@ip-172-31-32-55:~$ curl -i http://localhost
HTTP/1.1 200 OK
Server: nginx/1.28.3 (Ubuntu)
Date: Sat, 26 Dec 2026 07:48:29 GMT
Content-Type: text/html
Content-Length: 28
Last-Modified: Sat, 26 Dec 2026 07:48:10 GMT
Connection: keep-alive
ETag: "6b2f713a-1c"
Accept-Ranges: bytes

Cloud workspace is running.
```

## 8. AI API 호출

### 사용 서비스와 키 관리

```text
서비스: Google Gemini API
모델 엔드포인트: gemini-2.5-flash:generateContent
인증 방식: x-goog-api-key 헤더
환경변수: GEMINI_API_KEY
```

API 키 값은 문서에 기록하지 않았다. 인스턴스의 현재 셸에서 환경변수 설정 여부만 다음 명령으로 확인했다.

```bash
if [ -n "$GEMINI_API_KEY" ]; then
  echo "GEMINI_API_KEY is set"
else
  echo "GEMINI_API_KEY is not set"
fi
```

```text
GEMINI_API_KEY is set
```

### 요청 명령

실제 API 키 값은 명령이나 문서에 포함하지 않고 환경변수 참조로 호출했다.

```bash
curl -i -sS \
  -X POST 'https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent' \
  -H 'Content-Type: application/json' \
  -H "x-goog-api-key: ${GEMINI_API_KEY}" \
  -d '{"contents":[{"parts":[{"text":"한 문장으로 클라우드 서버를 소개해 주세요."}]}]}'
```

### 실제 응답 원문

```text
HTTP/2 200
x-gemini-service-tier: standard
content-type: application/json; charset=UTF-8
vary: X-Origin
vary: Referer
vary: Origin,Accept-Encoding
date: Sat, 26 Dec 2026 07:59:55 GMT
server: scaffolding on HTTPServer2
x-xss-protection: 0
x-frame-options: SAMEORIGIN
x-content-type-options: nosniff
server-timing: gfet4t7; dur=1376
alt-svc: h3=":443"; ma=2592000,h3-29=":443"; ma=2592000
accept-ranges: none

{
  "candidates": [
    {
      "content": {
        "parts": [
          {
            "text": "클라우드 서버는 물리적인 컴퓨터를 직접 사는 대신, 인터넷을 통해 필요한 만큼 빌려서 언제 어디서나 유연하게 사용할 수 있는 가상 서버입니다.",
            "thoughtSignature": "EqQBCqEBAVjVB3uSbM3cmnz0jugUw5TXd3B+U7COB6eiGtYLZY1FNz1wZjiq9JvTvhxHmw3GwZ/ZPovn/XVg2BBoC2f/9euI66LJq6pVcbCB2GZ31DlzPTz5qhFoI5uNWGLqugc3gCZmhszn6OO0zxLVxg4UBHHngysi3QTAgLTzBIt/TdL/611tA0Ir8WR/XYFWyfOJxs5Ycw6EWeoT1c/kZ3+wCao="
          }
        ],
        "role": "model"
      },
      "finishReason": "STOP",
      "index": 0
    }
  ],
  "usageMetadata": {
    "promptTokenCount": 12,
    "candidatesTokenCount": 35,
    "totalTokenCount": 47,
    "promptTokensDetails": [
      {
        "modality": "TEXT",
        "tokenCount": 12
      }
    ],
    "serviceTier": "standard"
  },
  "modelVersion": "gemini-3.5-flash-lite",
  "responseId": "-nMva-mHC66K4t4Pk8nxsAc"
}
```

응답 상태는 `HTTP/2 200`이며, 사용량은 입력 12토큰·출력 35토큰·총 47토큰으로 기록되었다.

### API 키 제거

호출 후 셸 환경변수에서 API 키를 제거했다.

```bash
unset GEMINI_API_KEY
if [ -z "$GEMINI_API_KEY" ]; then
  echo "GEMINI_API_KEY is unset"
else
  echo "GEMINI_API_KEY is still set"
fi
```

```text
GEMINI_API_KEY is unset
```

## 9. CloudTrail 이벤트 기록 확인

CloudTrail 이벤트 기록에서 인스턴스 ID `i-066a8f9b18c03f532`로 조회했다.

확인된 `RunInstances` 이벤트:

| 항목 | 실제 값 |
| --- | --- |
| 이벤트 이름 | `RunInstances` |
| 이벤트 시각 | 2026-12-26 16:16:55 (UTC+09:00) |
| 이벤트 소스 | `ec2.amazonaws.com` |
| 리소스 ID | `i-066a8f9b18c03f532` |
| VPC | `vpc-0601ee647047982d4` |
| 서브넷 | `subnet-06e6d7e8d3434d146` |
| AMI | `ami-051e7e5ff9c53105f` |
| 키페어 | `practice-key` |
| 보안 그룹 이름 | `cloud-ai-sg` |
| 보안 그룹 ID | `sg-0b7e101e544f06ece` |
| 네트워크 인터페이스 | `eni-06773116e198167e1` |
| 사용자 표시 | `f4e80458-40e1-706...`로 일부만 표시됨 |

사용자 ARN 전체 값은 CloudTrail의 `RunInstances` 상세 화면에서 확인할 수 있으므로, 화면에 표시되지 않은 부분은 추정하지 않는다.

## 10. EBS 루트 볼륨 확인

EC2 콘솔의 **Elastic Block Store → 볼륨**에서 인스턴스의 루트 볼륨을 확인했다.

| 항목 | 실제 값 |
| --- | --- |
| 볼륨 ID | `vol-0597637e7eae206b8` |
| 유형 | `gp3` |
| 크기 | `8 GiB` |
| IOPS | `3000` |
| 처리량 | `125` |
| 생성 시각 | 2026-12-26 16:16 (UTC+09:00) |
| 가용 영역 표시 | `apse2-az3` |
| 소스 스냅샷 | `snap-013e5b62...` (화면에서 일부만 표시) |

## 11. CloudTrail 종료 이벤트 확인

인스턴스 ID `i-066a8f9b18c03f532`로 다시 조회하여 `TerminateInstances` 이벤트를 확인했다.

| 항목 | 실제 값 |
| --- | --- |
| 이벤트 이름 | `TerminateInstances` |
| 이벤트 시각 | 2026-12-26 17:34:21 (UTC+09:00) |
| 이벤트 소스 | `ec2.amazonaws.com` |
| 리소스 유형 | `AWS::EC2::Instance` |
| 인스턴스 ID | `i-066a8f9b18c03f532` |
| 사용자 표시 | `f4e80458-40e1-706...`로 일부만 표시됨 |

`RunInstances`와 `TerminateInstances`가 모두 CloudTrail 이벤트 기록에 남은 것을 확인했다.

## 12. 유료 전환 후 IAM 권한 확인

유료 전환 후 IAM 사용자 `practice_user`의 **권한** 탭을 확인했다.

직접 연결된 관리형 정책 3개:

```text
AmazonEC2FullAccess
AWSCloudShellFullAccess
AWSCloudTrail_ReadOnlyAccess
```

사용자 ARN:

```text
arn:aws:iam::594069950341:user/practice_user
```

정책 연결은 완료되었지만, 현재 화면의 **보안 자격 증명** 탭에는 콘솔 로그인 활성화 항목이 표시되지 않는다. 따라서 New Project 환경의 IAM 콘솔 로그인 제한은 유료 전환 후에도 계속 적용되는 것으로 기록한다. 액세스 키는 생성하지 않았다.
