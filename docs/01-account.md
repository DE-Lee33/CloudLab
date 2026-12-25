# 1. 계정 생성과 보안 설정

## 설정한 것
- 루트 계정 MFA 설정 (인증 앱)
- Budgets 월 $5 예산 알림 (50 / 80 / 100%)
- 평소 작업용 IAM 관리자 사용자 생성 (실습 편의상 AdministratorAccess 사용)

## 트러블슈팅: 의도하지 않은 조직 연결

### 증상
- 직접 만든 적 없는 조직(AWS Organizations)과 SCP가 계정에 적용되어 있었음
- 에러에 루트가 아닌 `AccountFullAccessRole` 세션이 표시됨
- IAM 사용자의 콘솔 비밀번호 생성이 조직 정책으로 차단됨

### 원인
구글 계정으로 가입하는 `Sign up for AWS (new)` 방식을 사용했음. 이 방식은 AWS가 관리하는 조직 안에 프로젝트를 만들고, SCP도 AWS가 관리하며, 루트 사용자를 만들지 않음.

### 해결
`Sign up for AWS (advanced)` 방식으로 새 계정을 만들어 계정 설정을 직접 제어할 수 있게 함.

### 배운 점
가입 방식에 따라 계정 구조와 직접 제어할 수 있는 권한 범위가 달라짐.

### 참고
- [AWS 가입 방식 비교](https://docs.aws.amazon.com/accounts/latest/reference/sign-up-for-aws.html)

## 남은 과제 / 한계
- 기존 계정 해지 필요
