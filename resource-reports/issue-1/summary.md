## 📊 분석 결과 요약 — internhasha

### 🔍 감지된 스택

- **런타임**: JVM 17 (Kotlin)
- **프레임워크**: Spring Boot 3.4.1
- **앱 타입**: Backend API Server
- **컨테이너**: Dockerfile (amazoncorretto:17-alpine-jdk)
- **노출 포트**: 8080

### ☁️ 필요 AWS 리소스

| 리소스                        | Prod                                   | Dev                                     | 관리 주체 |
| ----------------------------- | -------------------------------------- | --------------------------------------- | --------- |
| ECR                           | internhasha-prod/server                | internhasha-dev/server                  | 인프라팀  |
| Secrets Manager               | internhasha/prod/*                     | internhasha/dev/*                       | 인프라팀  |
| IAM Role (IRSA)               | internhasha-OnPodProd                  | internhasha-OnPodDev                    | 인프라팀  |
| IAM Policy (IRSA)             | internhasha-SecretManagerAccessProd    | internhasha-SecretManagerAccessDev      | 인프라팀  |
| IAM User (CICD)               | internhasha-CICD                       | 공용                                    | 인프라팀  |
| Route 53 (Backend)            | internhasha-api.wafflestudio.com       | internhasha-api-dev.wafflestudio.com    | 인프라팀  |
| RDS (MySQL)                   | ✅                                     | ✅                                      | 인프라팀  |
| ElastiCache (Redis)           | ✅                                     | ✅                                      | 인프라팀  |

### 💾 리소스 추정

| 항목   | Request | Limit | 근거                              |
| ------ | ------- | ----- | --------------------------------- |
| CPU    | 500m    | 1000m | Spring Boot heavy (파일 업로드, S3, DB) |
| Memory | 1Gi     | 2Gi   | Spring Boot heavy (파일 업로드, S3, DB) |

### 🔐 IAM 권한 요약

**IRSA (`internhasha-SecretManagerAccessProd`)**

> 앱이 런타임에 AWS SDK로 직접 호출하는 서비스만 포함

- `secretsmanager:GetSecretValue` for `internhasha/prod/*`, `internhasha/dev/*`
- `s3:GetObject`, `s3:PutObject`, `s3:DeleteObject` for S3 buckets
- `s3:ListBucket` for bucket listing operations

**CICD (`internhasha-CICDPushPolicy`)**

- ECR push/pull: internhasha-prod/server, internhasha-dev/server

### 📋 다음 단계

- [ ] `<NAMESPACE>` — EKS 네임스페이스 지정
- [ ] `<ACCOUNT_ID>` — AWS 계정 ID
- [ ] IRSA Role 생성: `internhasha-OnPodProd` / `internhasha-OnPodDev`
- [ ] IAM User 생성: `internhasha-CICD` → AccessKey 발급 → GitHub Secrets 등록
- [ ] Secrets Manager에 시크릿 생성 후 ExternalSecret `key` 경로 확인
- [ ] `<YOUR_DOMAIN>` 실제 도메인으로 교체
- [ ] ExternalSecret `secretStoreRef.name` — 클러스터의 실제 ClusterSecretStore 이름 확인
- [ ] Probe 경로 — 실제 헬스체크 엔드포인트 확인
- [ ] RDS MySQL 인스턴스 생성 및 데이터베이스 설정
- [ ] ElastiCache Redis 클러스터 생성 및 연결 설정
- [ ] S3 버킷 생성 (public/private)
- [ ] CloudFront 키 페어 설정

> ⚠️ 생성된 IAM 정책은 baseline입니다. 배포 전 보안 검토 후 최소 권한으로 조정하세요.
> 민감한 정보는 절대 파일에 직접 기입하지 마세요.