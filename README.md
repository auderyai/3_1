# AWS 3 1 클라우드 작업 공간 만들기

이 저장소는 AWS(Amazon Web Services) 서울 리전(`ap-northeast-2`)에서 수행한 3-1 실습의 제출용 기록이다.
실습용 IAM(Identity and Access Management) 접근 확인, EC2(Elastic Compute Cloud) 생성과 SSH(Secure Shell) 접속, Nginx HTTP(HyperText Transfer Protocol) 응답, 중지·시작 보너스,
CloudTrail 확인, 자원 정리 결과를 과제에서 지정한 Markdown 파일에 기록했다.

## 이 문서에 나오는 약어 설명

이 문서에 등장하는 약어를 정리했다. 클라우드를 처음 접하는 사용자도 이해할 수 있도록 쉽게 풀어 설명한다.

| 약어 | 원래 용어 | 쉬운 설명 |
|---|---|---|
| AI | Artificial Intelligence (인공지능) | 사람처럼 글을 읽고 쓰고 대화할 수 있도록 만든 컴퓨터 프로그램이다. 챗봇이나 번역기가 대표적인 예다. 이 실습에서는 AI 서비스에 질문을 보내고 답변을 받는다. |
| API | Application Programming Interface (응용 프로그램 인터페이스) | 프로그램끼리 정보를 주고받기 위한 약속된 창구다. 식당 카운터에서 메뉴판대로 주문하면 음식이 나오듯이, 정해진 형식으로 요청을 보내면 결과를 돌려준다. 'AI API'는 AI 프로그램에 질문을 보내는 창구를 뜻한다. |
| AWS | Amazon Web Services (아마존 웹 서비스) | 아마존이 운영하는 인터넷 기반 컴퓨팅 대여 서비스다. 서버(다른 사람에게 서비스를 제공하는 컴퓨터), 저장 공간, 네트워크 장비를 직접 사지 않아도 웹 브라우저에서 클릭 몇 번으로 서버를 만들고 삭제할 수 있다. 쓴 만큼만 요금을 내는 종량제 방식이다. |
| EC2 | Elastic Compute Cloud (탄력적 컴퓨팅 클라우드) | AWS에서 빌려 쓰는 가상 컴퓨터(서버)다. 내 책상 위의 컴퓨터 대신 아마존 데이터센터에 있는 컴퓨터를 인터넷으로 켜고 쓰고 끌 수 있다. 필요 없어지면 삭제하며, 삭제 후에는 요금이 나가지 않는다. |
| HTTP | HyperText Transfer Protocol (하이퍼텍스트 전송 규약) | 웹 브라우저(Chrome, Edge 등)와 웹 서버가 웹 페이지를 주고받을 때 쓰는 약속이다. 인터넷 주소가 `http://`로 시작하면 이 약속을 쓴다는 뜻이다. 서버가 `200 OK`를 보내면 '요청한 페이지를 정상적으로 보내 줬다'는 의미다. |
| IAM | Identity and Access Management (신원 및 접근 관리) | AWS에서 '누가 무엇을 할 수 있는지' 설정하는 서비스다. 건물 출입증처럼 사용자마다 들어갈 수 있는 서비스와 할 수 있는 일(권한)을 정한다. 예를 들어 '이 사용자는 서버를 만들 수 있지만 삭제는 못 한다'처럼 제한할 수 있다. |
| SSH | Secure Shell (보안 셸) | 인터넷을 통해 다른 컴퓨터에 안전하게 원격 접속하는 방법이다. 주고받는 모든 데이터가 암호화되어 전송되므로 비밀번호나 명령어가 중간에서 도청되지 않는다. 이 실습에서는 SSH로 AWS의 EC2 서버에 접속해 명령어를 실행한다. |

## 제출 파일

```text
.
|-- docs/
|   |-- cleanup-checklist.md
|   |-- run-log.md
|   `-- troubleshooting.md
`-- README.md
```

#### 디렉토리 구조 한 줄씩 해설

- **`.`** — 현재 디렉토리(저장소의 최상위 폴더)를 나타내는 기호다. 이 점을 기준으로 아래에 있는 모든 파일과 폴더가 이 저장소에 포함된다.
- **`|-- docs/`** — `docs`라는 하위 폴더다. 끝의 `/`(슬래시)는 파일이 아니라 폴더임을 뜻한다. 실습 상세 기록 문서 3개가 이 안에 들어 있다.
- **`|   |-- cleanup-checklist.md`** — 자원 점검 및 정리 체크리스트. 실습에 사용한 AWS 자원 목록과 삭제 확인 결과를 기록한다.
- **`|   |-- run-log.md`** — 실행 기록. EC2 생성부터 Nginx 설치, 보너스 과제, 정리까지 모든 명령어와 출력을 순서대로 기록한다.
- **`` |   `-- troubleshooting.md ``** — 오류 및 조치 기록. 실습 중 발생한 오류 메시지와 해결 방법을 기록한다. `` ` ``은 해당 폴더의 마지막 항목임을 나타내는 트리 기호다.
- **`` `-- README.md ``** — 저장소 최상위에 있는 현재 파일이다. GitHub에서 저장소를 열면 이 파일이 첫 화면으로 자동 표시된다.

- [클라우드 자원 점검 및 정리 체크리스트](docs/cleanup-checklist.md)
- [클라우드 인스턴스 및 AI(Artificial Intelligence) API(Application Programming Interface) 실행 기록](docs/run-log.md)
- [오류 및 조치 기록](docs/troubleshooting.md)

## 실습 계정과 리전

- AWS 계정: `161987605390`
- 조직 관리 계정: `085293014868`
- 작업 리전: 서울 `ap-northeast-2`
- 실행 역할: `AccountFullAccessRole`

시드니 리전(`ap-southeast-2`)에서 수행한 이전 보고서는 제출 기록에서 제거했다.
API 키, 비밀번호, 개인 키 내용은 저장하지 않았다.
