# Bootstrap Overview — Week 0 + 8 Repo 생성

## 1. Week 0 체크리스트 (5일, 팀장 + SRE 2명)

### Day 1 (월): AWS 인프라 베이스
- [ ] AWS 계정 IAM Role 생성 (GitHub Actions OIDC, ArgoCD, EKS Worker)
- [ ] VPC + Public/Private Subnet (2 AZ)
- [ ] NAT Gateway + Internet Gateway
- [ ] Route53 도메인 (api.mindflow.app, api-dev/staging.mindflow.app)

→ 상세: [AWS_INFRA_SETUP.md](AWS_INFRA_SETUP.md)

### Day 2 (화): EKS + 데이터 인프라
- [ ] EKS 클러스터 (1.30+, Managed Node Group 또는 Karpenter)
- [ ] RDS for PostgreSQL Multi-AZ (16, pgvector 0.7+ 활성)
- [ ] MSK 클러스터 (또는 Confluent Cloud 시작)
- [ ] ElastiCache for Redis (cluster mode)
- [ ] S3 버킷 (mindflow-attachments-{env}, mindflow-backups-{env})
- [ ] ECR 레지스트리 8개 (서비스마다)

### Day 3 (수): K8s 부가 인프라
- [ ] AWS Load Balancer Controller (ALB Ingress)
- [ ] cert-manager (Let's Encrypt 자동 갱신)
- [ ] External Secrets Operator (AWS Secrets Manager 연동)
- [ ] Karpenter (Auto-scaling, 선택)
- [ ] Prometheus + Grafana + Tempo + Loki (또는 Datadog/Grafana Cloud)

### Day 4 (목): ArgoCD + GitOps
- [ ] ArgoCD 설치 (helm)
- [ ] ArgoCD GitHub 연동 (Personal Access Token)
- [ ] ArgoCD UI 접근 (https://argocd.mindflow.app)
- [ ] mindflow-gitops repo 생성 + 초기 ApplicationSet
- [ ] Project "mindflow" 생성 (RBAC)
- [ ] Slack 알림 연동

### Day 5 (금): 8 GitHub Repo + Avro 워크샵
- [ ] **GitHub repo 8개** 생성 + protected branches:
  1. `mindflow-core`
  2. `mindflow-identity`
  3. `mindflow-notification`
  4. `mindflow-bff`
  5. `mindflow-shared` (Avro + Java lib)
  6. `mindflow-frontend` (Flutter)
  7. `mindflow-mirror` (자동 미러)
  8. `mindflow-gitops` (이미 Day 4에 생성됨)
- [ ] Repo skeleton 적용 ([SERVICE_BOOTSTRAP.md](SERVICE_BOOTSTRAP.md), [SHARED_BOOTSTRAP.md](SHARED_BOOTSTRAP.md), [FRONTEND_BOOTSTRAP.md](FRONTEND_BOOTSTRAP.md), [GITOPS_BOOTSTRAP.md](GITOPS_BOOTSTRAP.md))
- [ ] CI 워크플로 적용 ([CI_CD_WORKFLOWS.md](CI_CD_WORKFLOWS.md))
- [ ] **Avro 스키마 워크샵** (전체 7명, 0.5일) — 이벤트 11종 정의
- [ ] **Spring Modulith 학습** (BE 4명, 0.5일)
- [ ] **Drift (SQLite) 학습** (FE 2명, 0.5일)
- [ ] Pair programming 페어 합의 (Yjs/RAG/3-way merge/Admin)
- [ ] 코드 리뷰 SLA 2시간 Slack 봇 가동

> **Week 0 종료 기준**: Week 1 첫째 날 7명이 자기 담당 repo clone + 로컬 docker-compose 실행 가능 + ArgoCD UI에서 빈 service 5개 등록 확인.

## 2. 8 Repo 생성 명령

```bash
# GitHub CLI 사용 (gh) — 8개 repo 일괄 생성
ORG="Public-Project-Area-Oragans"
REPOS=(
  "mindflow-core"
  "mindflow-identity"
  "mindflow-notification"
  "mindflow-bff"
  "mindflow-shared"
  "mindflow-frontend"
  "mindflow-mirror"
  "mindflow-gitops"
)

for repo in "${REPOS[@]}"; do
  gh repo create "$ORG/$repo" --private --description "MindFlow $repo" --add-readme
  # Branch protection
  gh api -X PUT "repos/$ORG/$repo/branches/main/protection" \
    --field required_status_checks='{"strict":true,"contexts":["test","build-and-push"]}' \
    --field enforce_admins=false \
    --field required_pull_request_reviews='{"required_approving_review_count":1}' \
    --field restrictions=null
done
```

## 3. Repo별 책임 매트릭스

| Repo | Owner | Backup | Tier | 주요 산출물 |
|------|-------|--------|------|---------|
| mindflow-core | BE2 + BE3 (페어) | 팀장 | 1 | Spring Boot 서비스 (Modulith) |
| mindflow-identity | BE1 | BE2 | 1 | Spring Boot 서비스 |
| mindflow-notification | SRE | 팀장 | 1 | Spring Boot 서비스 |
| mindflow-bff | 팀장 | BE1 | 1 | Spring Boot 서비스 |
| mindflow-shared | 팀장 | — | 1 | Avro 스키마 + Java 라이브러리 |
| mindflow-frontend | FE1 (Web), FE2 (Mobile) | — | 1 | Flutter 앱 |
| mindflow-mirror | (CI 자동) | — | 2 | 미러 — 직접 commit 금지 |
| mindflow-gitops | SRE | 팀장 | 3 대체 | K8s manifest |

## 4. Week 1 시작 시 첫 commit 권장

각 Tier 1 서비스 owner는 Week 1 Day 1에:
1. Repo clone
2. `SERVICE_BOOTSTRAP.md` 또는 해당 repo 문서에서 skeleton 복사
3. 로컬 docker-compose 실행
4. `./gradlew bootRun` 실행 → `/actuator/health` 200 확인
5. 첫 PR 생성 — README 업데이트 정도의 간단한 PR로 CI/CD 흐름 검증
6. PR merge → ArgoCD가 EKS dev에 배포되는지 확인

## 5. 의존 순서

서비스 부트스트랩 순서 (의존성 고려):

```
1. mindflow-shared       (Avro 스키마 + JWT 검증 라이브러리)
   └─ 다른 모든 서비스의 의존성
2. mindflow-gitops       (ArgoCD ApplicationSet + 빈 Application 등록)
   └─ Day 1부터 EKS에 빈 service 등록
3. mindflow-identity     (JWT 발급 + 워크스페이스 권한)
   └─ Core/BFF의 인증 의존성
4. mindflow-core, mindflow-notification, mindflow-bff (병렬)
5. mindflow-frontend     (BFF endpoint 정의 후)
6. mindflow-mirror       (Tier 1 모두 셋업 후 CI 자동 동기화 시작)
```

## 6. 부트스트랩 검증 시나리오 (Week 1 Day 1 종료 시점)

- [ ] 7명 모두 자기 담당 repo clone 성공
- [ ] 7명 모두 로컬 docker-compose up 성공
- [ ] 4 서비스 모두 `/actuator/health` 200 응답
- [ ] mindflow-frontend `flutter run -d chrome` 성공
- [ ] 첫 PR 5건 머지 → ArgoCD UI에서 EKS dev에 5 service 배포 확인
- [ ] Slack #deploys 채널에 ArgoCD 알림 도착
- [ ] mindflow-mirror에 5 repo 디렉토리 자동 생성됨

이 6가지 모두 통과하면 Week 1 본격 코드 작업 시작.
