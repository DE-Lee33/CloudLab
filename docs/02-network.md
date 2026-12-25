# 2. 네트워크·리눅스 기초

## 환경
Windows WSL (Ubuntu)

## 실습과 관찰
- nginx를 실행하고 `curl`로 응답 확인, `ps`로 프로세스 확인
- nginx를 중지하면 80번 포트에서 요청을 받는 프로세스가 없어 `curl`이 실패함
- master 프로세스는 설정을 읽고 worker를 관리하며, worker는 낮은 권한(`www-data`)으로 요청을 처리함
