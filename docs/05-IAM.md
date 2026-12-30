# 5. 권한 관리: IAM

## 목표
IAM 사용자·그룹·역할에 정책을 적용해, 허용한 작업만 되고 나머지는 거부되는 것을 확인한다.

## 환경
- 서울 리전(ap-northeast-2)
- EC2: Amazon Linux, t3.micro
- S3 버킷: `cloudlab-m5-123`, `cloudlab-m5-other-123`

## 1. 그룹에 읽기 전용 권한 부여
`s3-readers` 그룹에 `AmazonS3ReadOnlyAccess`를 연결하고 `s3-test` 사용자를 추가했다.

| 시도 | 결과 |
|---|---|
| `text.txt` 다운로드 | 성공 |
| `text2.txt` 업로드 | 거부 |
| `text.txt` 삭제 | 거부 |

![다운로드](../screenshots/05-user-download.png)

![업로드 거부](../screenshots/05-user-upload-denied.png)

![삭제 거부](../screenshots/05-user-delete-denied.png)

## 2. EC2에 역할 연결
`ec2-s3-readonly` 역할(`AmazonS3ReadOnlyAccess`)을 EC2에 연결했다. 서버에 액세스 키를 입력하지 않았다.

```bash
aws configure list                     # 자격 증명 출처: iam-role
aws s3 cp t.txt s3://cloudlab-m5-123/  # AccessDenied (s3:PutObject)
```

![역할 업로드 거부](../screenshots/05-role-upload-denied.png)

## 3. 버킷 하나만 허용하는 정책
`s3-readers` 그룹의 관리형 정책을 제거하고 인라인 정책 `m5-one-bucket`을 적용했다.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListAllMyBuckets",
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": ["s3:ListBucket", "s3:GetBucketLocation"],
      "Resource": "arn:aws:s3:::cloudlab-m5-123"
    },
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::cloudlab-m5-123/*"
    }
  ]
}
```

`cloudlab-m5-other-123`의 객체 목록은 `s3:ListBucket` 허용이 없어 거부됐다.

![다른 버킷 거부](../screenshots/05-one-bucket-denied.png)

## 한계
- `s3:ListAllMyBuckets`를 허용해 다른 버킷의 이름은 보임
- `s3-test`에는 MFA를 설정하는 절차를 두지 않음 (실습용 사용자)
