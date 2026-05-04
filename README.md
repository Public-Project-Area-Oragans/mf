# MindFlow

경량 개인 지식 관리(PKM) 시스템. Obsidian의 핵심 기능(마크다운 노트, 위키 링크, 백링크, 그래프 시각화)을 Flutter Web + Android에서 제공하며, 하이브리드 검색과 오프라인 우선 기능을 통합한다.

## 핵심 차별화

- **팀 협업**: 워크스페이스 기반 멀티유저 지식 공유 (Obsidian이 구조적으로 불가능한 영역)
- **AI RAG 검색**: 네이티브 시맨틱 Q&A (플러그인이 아닌 핵심 기능)
- **오프라인 우선**: Drift(SQLite) 로컬 저장 + 3-way merge 자동 동기화
- **하이브리드 검색**: Elasticsearch(키워드) + pgvector(시맨틱) + RRF 병합

## 기술 스택

| 레이어 | 기술 | 버전 |
|--------|------|------|
| Backend | Spring Boot + Java | 4.0.6 / 21 LTS |
| Modularization | Spring Modulith | 2.0.5 |
| Database | PostgreSQL + pgvector | 16 / 0.7+ |
| Search | Elasticsearch (nori) | 8.x |
| Cache/Session | Redis | 7.x |
| Message Queue | Apache Kafka (KRaft) | 3.7+ |
| Storage | MinIO (S3-compatible) | latest |
| Frontend | Flutter | 3.24+ |
| Local DB | Drift (SQLite) | latest |
| Embedding | OpenAI + Ollama (fallback) | — |
| Observability | OpenTelemetry + Tempo + Prometheus + Grafana | — |

## 프로젝트 구조

```
mindflow/
├── backend/              # Spring Boot (Gradle)
│   └── src/
│       └── main/java/com/mindflow/
│           ├── user/         # 인증, JWT, 프로필
│           ├── workspace/    # 워크스페이스 CRUD, 멤버
│           ├── note/         # 노트 CRUD, 위키 링크, 버전
│           ├── search/       # ES 인덱싱, 벡터 검색, RRF
│           ├── embedding/    # 청킹, 임베딩, 캐시
│           ├── attachment/   # 파일 업로드, 썸네일
│           ├── graph/        # BFS 그래프 데이터
│           └── common/       # 공통 설정, 이벤트, 예외
├── frontend/             # Flutter (Web + Android)
│   └── lib/
├── infra/                # Docker Compose, OTel, Prometheus
│   ├── docker-compose.yml
│   ├── otel-collector-config.yml
│   └── prometheus.yml
├── docs/                 # 프로젝트 산출물 17종
└── .github/              # CI/CD workflows
```

## 개발 환경 설정

### 사전 요구사항

- Java 21 LTS
- Flutter 3.24+
- Docker & Docker Compose
- Git

### 로컬 실행

```bash
# 1. 인프라 실행
cd infra
docker compose up -d

# 2. 백엔드 실행
cd backend
./gradlew bootRun --args='--spring.profiles.active=local'

# 3. 프론트엔드 실행
cd frontend
flutter run -d chrome   # Web
flutter run -d <device> # Android
```

### 환경 변수

`.env` 파일을 프로젝트 루트에 생성:

```bash
JWT_SECRET=your-256-bit-secret-key-here-minimum-32-chars
OPENAI_API_KEY=sk-...
```

상세 환경 설정: [Wiki - 10_환경_설정_템플릿](https://github.com/Public-Project-Area-Oragans/mf/wiki/10_%ED%99%98%EA%B2%BD_%EC%84%A4%EC%A0%95_%ED%85%9C%ED%94%8C%EB%A6%BF)

## 개발 일정

**총 18주** (Phase 1~9)

| Phase | 기간 | 내용 |
|-------|------|------|
| 1 | 2주 | 인프라/인증/권한 |
| 2 | 3주 | 노트 CRUD, 위키 링크, 동기화 기반 |
| 3 | 3주 | 그래프, 하이브리드 검색, ES 인덱싱 |
| 4 | 2주 | 임베딩, pgvector, Ollama 폴백 |
| 5 | 1주 | 첨부파일, 버전 관리 |
| 6 | 2주 | Android 오프라인, 3-way merge |
| 7 | 1주 | 모니터링, Rate limiting, DLQ |
| 8 | 1주 | RAG Q&A 기본 기능 |
| 9 | 3주 | Yjs CRDT 실시간 협업 편집 |

상세 스케줄: [Wiki - 17_스케줄](https://github.com/Public-Project-Area-Oragans/mf/wiki/17_%EC%8A%A4%EC%BC%80%EC%A4%84)

## 문서

프로젝트 전체 문서는 [GitHub Wiki](https://github.com/Public-Project-Area-Oragans/mf/wiki)에서 확인할 수 있습니다.

- [아키텍처 설계서](https://github.com/Public-Project-Area-Oragans/mf/wiki)
- [프로젝트 산출물 17종](https://github.com/Public-Project-Area-Oragans/mf/wiki/01_%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8_%EA%B3%84%ED%9A%8D%EC%84%9C)

## 라이센스

Private Repository
