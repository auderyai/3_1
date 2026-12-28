# AWS 3 1 클라우드 작업 공간 만들기

이 저장소는 AWS 서울 리전(`ap-northeast-2`)에서 수행한 3-1 실습의 제출용 기록이다.
실습용 IAM 접근 확인, EC2 생성과 SSH 접속, Nginx HTTP 응답, 중지·시작 보너스,
CloudTrail 확인, 자원 정리 결과를 과제에서 지정한 Markdown 파일에 기록했다.

## 제출 파일

```text
.
|-- docs/
|   |-- cleanup-checklist.md
|   |-- handover-3-2.md
|   |-- run-log.md
|   `-- troubleshooting.md
|-- 3-2.md
`-- README.md
```

- [클라우드 자원 점검 및 정리 체크리스트](docs/cleanup-checklist.md)
- [3-2 작업 인수인계서](docs/handover-3-2.md)
- [3-2 과제 원문](3-2.md)
- [클라우드 인스턴스 및 AI API 실행 기록](docs/run-log.md)
- [오류 및 조치 기록](docs/troubleshooting.md)

## 실습 계정과 리전

- AWS 계정: `161987605390`
- 조직 관리 계정: `085293014868`
- 작업 리전: 서울 `ap-northeast-2`
- 실행 역할: `AccountFullAccessRole`

시드니 리전(`ap-southeast-2`)에서 수행한 이전 보고서는 제출 기록에서 제거했다.
API 키, 비밀번호, 개인 키 내용은 저장하지 않았다.
