# MindFlow 부트스트랩 문서

> **목적**: 4주 코드 sprint 시작 전(Week 0 인프라 사전 트랙) 또는 시작 시점에 사용할 **부트스트랩 템플릿** 모음.
>
> **작성 시점**: 2026-05-07 (스케줄 v3.0 MSA 피벗 직후)
>
> **사용 시점**: Week 0 인프라 사전 트랙 진입 시 또는 실제 개발 작업 시작 시.

## 문서 구성

| 파일 | 내용 |
|------|------|
| [BOOTSTRAP_OVERVIEW.md](BOOTSTRAP_OVERVIEW.md) | 전체 부트스트랩 흐름, 8 repo 생성 순서, Week 0 체크리스트 |
| [SERVICE_BOOTSTRAP.md](SERVICE_BOOTSTRAP.md) | Java 서비스 4개 (core/identity/notification/bff) skeleton — build.gradle.kts, application.yml, Dockerfile, Main class |
| [SHARED_BOOTSTRAP.md](SHARED_BOOTSTRAP.md) | mindflow-shared (Avro 스키마 + Java 공통 라이브러리) |
| [FRONTEND_BOOTSTRAP.md](FRONTEND_BOOTSTRAP.md) | mindflow-frontend (Flutter Web + Mobile) |
| [GITOPS_BOOTSTRAP.md](GITOPS_BOOTSTRAP.md) | mindflow-gitops (ArgoCD ApplicationSet + Kustomize base/overlays) |
| [CI_CD_WORKFLOWS.md](CI_CD_WORKFLOWS.md) | GitHub Actions 워크플로 (CI + ECR + GitOps + 미러 동기화) |
| [AWS_INFRA_SETUP.md](AWS_INFRA_SETUP.md) | Week 0 AWS 인프라 (EKS, RDS, MSK, ElastiCache, ArgoCD) |
| [LOCAL_DEV_ENV.md](LOCAL_DEV_ENV.md) | 로컬 개발 환경 (docker-compose 11 컨테이너) |

## 위키와의 관계

이 폴더는 **부트스트랩 템플릿** (파일 내용 그대로 복사 가능). 결정/근거/규칙은 위키:

- `mf.wiki/19_레포_구조_및_GitOps.md` — 8 repo 구성 결정 + ArgoCD 흐름
- `mf.wiki/20_서비스_통신_규칙.md` — JWT claims, Kafka, Avro, Outbox/Inbox
- `mf.wiki/03_프로젝트_아키텍처_정의서.md` — ADR-001 (MSA 4 서비스), ADR-008 (GitOps), ADR-009 (1인 1서비스 금지)
- `mf.wiki/14_배포_가이드.md` — EKS + ArgoCD 배포 절차
- `mf.wiki/17_스케줄.md` — Week 0 인프라 + 4주 코드 sprint

## 사용 흐름

1. **결정 확인**: 위 위키 문서 검토 → 결정 사항이 여전히 유효한지 확인
2. **인프라 사전 트랙 (Week 0)**: `AWS_INFRA_SETUP.md`로 EKS/RDS/MSK/ArgoCD 셋업
3. **8 repo 생성**: `BOOTSTRAP_OVERVIEW.md`로 GitHub repo 생성
4. **각 repo skeleton 적용**: `SERVICE_BOOTSTRAP.md`, `SHARED_BOOTSTRAP.md`, `FRONTEND_BOOTSTRAP.md`, `GITOPS_BOOTSTRAP.md`의 파일 내용을 복사
5. **CI 워크플로 적용**: `CI_CD_WORKFLOWS.md`의 워크플로를 각 repo의 `.github/workflows/`에 복사
6. **로컬 개발 시작**: `LOCAL_DEV_ENV.md`로 docker-compose + 첫 서비스 실행 확인

## 주의

- 본 문서의 코드/파일 내용은 **2026-05-07 기준 권장값**. Spring Boot 4.0.6, Modulith 2.0.5, Java 21, Flutter 3.24, ArgoCD 2.10+, EKS 1.30+ 가정.
- 실제 개발 시작 시 최신 버전 확인 + 보안 패치 적용 필요.
- AWS 계정 ID, ECR 레지스트리 URL, Schema Registry URL, GitHub PAT 등은 환경별 시크릿으로 주입.
