# 4. 스토리지: S3와 EBS

## 목표
S3의 접근 통제와 정적 웹 호스팅을 확인하고, EBS 볼륨을 EC2에 연결해 S3와의 차이를 확인한다.

## 환경
- 서울 리전(ap-northeast-2)
- EC2: Amazon Linux 2023, t3.micro
- EBS: gp3 1GiB

## S3

### 1. 비공개 버킷
퍼블릭 액세스 차단을 유지한 상태에서는 객체 URL로 접속하면 `AccessDenied`가 반환된다. 콘솔에서는 로그인한 IAM 사용자 권한으로 다운로드할 수 있다.

![접근 거부](../screenshots/04-access-denied.png)

### 2. 버전 관리

| 삭제 방식 | 결과 | 복구 |
|---|---|---|
| 버전 ID를 지정하지 않고 삭제 | 삭제 마커 생성 | 마커를 삭제하면 복구 |
| 특정 버전을 지정해 삭제 | 해당 버전 영구 삭제 | 불가 |

### 3. 정적 웹사이트 호스팅
호스팅 활성화만으로는 접속이 거부되었다. 퍼블릭 액세스 차단을 해제하고 `s3:GetObject`만 허용하는 버킷 정책을 적용한 뒤 접속됐다.

![버킷 정책](../screenshots/04-bucket-policy.png)

![웹 페이지](../screenshots/04-website.png)

### 4. 수명 주기 규칙
현재 버전 객체를 30일 후 Standard-IA로 이동하도록 설정했다.

![수명 주기](../screenshots/04-lifecycle.png)

## EBS

### 1. 볼륨 연결과 마운트
인스턴스와 같은 가용 영역에 볼륨을 만들어 연결했다.

```bash
lsblk
sudo file -s /dev/nvme1n1
sudo mkfs -t xfs /dev/nvme1n1
sudo mkdir /data
sudo mount /dev/nvme1n1 /data
echo "hello ebs" | sudo tee /data/test.txt
```

![마운트 결과](../screenshots/04-ebs-mount.png)

### 2. 인스턴스 종료 후 볼륨
루트 볼륨은 인스턴스와 함께 삭제됐고, 추가로 연결한 볼륨은 `사용 가능` 상태로 남았다.

![남은 볼륨](../screenshots/04-ebs-remains.png)

## S3와 EBS의 차이

| 구분 | S3 | EBS |
|---|---|---|
| 방식 | 객체 스토리지 | 블록 스토리지 |
| 접근 | API, URL | EC2에 연결해 마운트 |
| 사용 전 준비 | 버킷 생성 | 포맷과 마운트 |

## 트러블슈팅

| 증상 | 원인 | 해결 |
|---|---|---|
| SSH `Permission denied (publickey)` | 인스턴스 이름(`ebs-lab`)을 사용자명으로 입력 | `ec2-user`로 접속 |
| `lsblk`에 EBS 볼륨이 안 보임 | SSH 접속 실패 상태에서 내 PC(WSL)에서 실행 | 프롬프트를 확인하고 서버에서 실행 |

## 한계
- S3 웹사이트 엔드포인트는 HTTPS를 지원하지 않음
- 버킷 정책이 `/*`라서 버킷의 모든 객체가 공개됨
- 30일 후 실제 전환은 확인하지 않았고, 이전 버전 만료 규칙은 없음
- `/etc/fstab`에 등록하지 않아 재부팅하면 마운트가 해제됨
- 종료 후 남은 볼륨을 다시 연결해 데이터를 읽는 것은 확인하지 않음

## 정리
S3 버킷, EC2 인스턴스, EBS 볼륨 삭제
