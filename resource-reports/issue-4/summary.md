# 📊 분석 결과 요약 — internhasha

## 🔍 감지된 스택

- **런타임**: JVM 17 (Amazon Corretto Alpine)
- **프레임워크**: Spring Boot 3.4.1, Kotlin 1.9.25
- **앱 타입**: Backend (REST API)
- **컨테이너**: Dockerfile 존재, amazoncorretto:17-alpine-jdk 베이스 이미지
- **노출 포트**: 8080

## ☁️ 필요 AWS 리소스

| 리소스                        | Prod                                   | Dev                                     | 관리 주체 |
| ----------------------------- | -------------------------------------- | --------------------------------------- | --------- |
| ECR                           | internhasha-prod/server                | internhasha-dev/server                  | 인프라팀  |
| Secrets Manager               | internhasha/prod/*                     | internhasha/dev/*                       | 인프라팀  |
| IAM Role (IRSA)               | internhasha-OnPodProd                  | internhasha-OnPodDev                    | 인프라팀  |
| IAM Policy (IRSA)             | internhasha-SecretManagerAccessProd    | internhasha-SecretManagerAccessDev      | 인프라팀  |
| IAM User (CICD)               | internhasha-CICD                       | 공용                                    | 인프라팀  |
| Route 53 (Backend)            | internhasha-api.wafflestudio.com       | internhasha-api-dev.wafflestudio.com    | 인프라팀  |
| RDS (MySQL 8.2.0)            | ✅                                     | ✅                                      | 인프라팀  |
| ElastiCache Redis            | ✅                                     | ✅                                      | 인프라팀  |

## 💾 리소스 추정

| 항목   | Request | Limit | 근거                             |
| ------ | ------- | ----- | -------------------------------- |
| CPU    | 250m    | 500m  | Spring Boot 기본값               |
| Memory | 512Mi   | 1Gi   | Spring Boot 기본값               |

## 🔐 IAM 권한 요약

**IRSA (`internhasha-SecretManagerAccessProd`)**

> 앱이 런타임에 AWS SDK로 직접 호출하는 서비스만 포함

- Secrets Manager 접근: `internhasha/prod/*`, `internhasha/dev/*`
- S3 접근: 공개/비공개 버킷에 대한 GetObject, PutObject, DeleteObject, ListBucket

**CICD (`internhasha-CICDPushPolicy`)**

- ECR push/pull: internhasha-prod/server, internhasha-dev/server

## 📋 다음 단계

- [ ] `<NAMESPACE>` — EKS 네임스페이스 지정
- [ ] `<ACCOUNT_ID>` — AWS 계정 ID
- [ ] IRSA Role 생성: `internhasha-OnProdPod` / `internhasha-OnPodDev`
- [ ] IAM User 생성: `internhasha-CICD` → AccessKey 발급 → GitHub Secrets 등록
- [ ] Secrets Manager에 시크릿 생성 후 ExternalSecret `key` 경로 확인
- [ ] MySQL RDS 인스턴스 생성 및 접속 정보 설정
- [ ] ElastiCache Redis 클러스터 생성 및 접속 정보 설정
- [ ] S3 버킷 생성: 공개/비공개 버킷
- [ ] CloudFront 배포 생성 및 키 페어 설정
- [ ] ExternalSecret `secretStoreRef.name` — 클러스터의 실제 ClusterSecretStore 이름 확인
- [ ] Probe 경로 — 실제 헬스체크 엔드포인트 확인 (현재: `/actuator/health/liveness`, `/actuator/health/readiness`)

> ⚠️ 생성된 IAM 정책은 baseline입니다. 배포 전 보안 검토 후 최소 권한으로 조정하세요.
> 민감한 정보는 절대 파일에 직접 기입하지 마세요.

## 🔧 주요 특징 및 고려사항

- **Spring Boot Actuator**: 헬스체크 엔드포인트 활성화됨 (`/actuator/health/liveness`, `/actuator/health/readiness`)
- **Redis 캐시**: 인증 및 세션 관리용으로 사용
- **S3 + CloudFront**: 파일 업로드/다운로드 기능 (공개/비공개 구분)
- **MySQL**: 메인 데이터베이스로 사용
- **이메일 전송**: Spring Mail (Gmail SMTP) 사용
- **JWT 인증**: JBcrypt, JJWT 사용
- **WaffleStudio 통합**: spring-boot-starter-waffle (Secrets Manager 통합)