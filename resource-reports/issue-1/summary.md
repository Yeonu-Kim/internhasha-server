## 📊 분석 결과 요약 — internhasha

### 🔍 감지된 스택

- **런타임**: JVM 17 (Amazon Corretto)
- **프레임워크**: Spring Boot 3.4.1, Kotlin 1.9.25
- **앱 타입**: Backend API
- **컨테이너**: Dockerfile (Amazon Corretto 17 Alpine 기반)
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
| ElastiCache Redis             | ✅                                     | ✅                                      | 인프라팀  |
| S3 (Public & Private)         | ✅                                     | ✅                                      | 인프라팀  |

### 💾 리소스 추정

| 항목   | Request | Limit | 근거                        |
| ------ | ------- | ----- | --------------------------- |
| CPU    | 250m    | 500m  | Spring Boot 기본값          |
| Memory | 512Mi   | 1Gi   | Spring Boot 기본값          |

### 🔐 IAM 권한 요약

**IRSA (`internhasha-SecretManagerAccessProd`)**

> 앱이 런타임에 AWS SDK로 직접 호출하는 서비스만 포함

- Secrets Manager: `internhasha/prod/*`, `internhasha/dev/*` 접근
- S3: Public/Private 버킷 읽기/쓰기/삭제 권한

**CICD (`internhasha-CICDPushPolicy`)**

- ECR push/pull: internhasha-prod/server, internhasha-dev/server

### 📋 다음 단계

- [ ] `<NAMESPACE>` — EKS 네임스페이스 지정
- [ ] `<ACCOUNT_ID>` — AWS 계정 ID
- [ ] IRSA Role 생성: `internhasha-OnPodProd` / `internhasha-OnPodDev`
- [ ] IAM User 생성: `internhasha-CICD` → AccessKey 발급 → GitHub Secrets 등록
- [ ] Secrets Manager에 시크릿 생성 후 ExternalSecret `key` 경로 확인
- [ ] ExternalSecret `secretStoreRef.name` — 클러스터의 실제 ClusterSecretStore 이름 확인
- [ ] Probe 경로 — Spring Boot Actuator 헬스체크 엔드포인트 확인
- [ ] RDS MySQL 인스턴스 및 ElastiCache Redis 클러스터 생성
- [ ] S3 버킷 생성 (Public/Private 분리)

### 🎯 감지된 AWS 서비스 사용

1. **S3**: 파일 업로드/다운로드 (CV, 포트폴리오, 회사 썸네일 등)
2. **CloudFront**: 프라이빗 파일 서빙용 Signed URL 생성
3. **Secrets Manager**: spring-waffle을 통한 설정값 주입
4. **ElastiCache Redis**: 인증 토큰 캐싱 및 세션 관리
5. **RDS MySQL**: 메인 데이터베이스
6. **SMTP/SES**: 이메일 발송 (JavaMailSender)

> ⚠️ 생성된 IAM 정책은 baseline입니다. 배포 전 보안 검토 후 최소 권한으로 조정하세요.
> 민감한 정보는 절대 파일에 직접 기입하지 마세요.