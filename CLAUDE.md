# MindFlow - Claude Code 프로젝트 컨텍스트

## 프로젝트 개요

MindFlow는 경량 PKM(Personal Knowledge Management) 시스템으로, Flutter Web + Android 클라이언트와 Spring Boot 백엔드로 구성된다. 핵심 차별화는 팀 협업 + AI RAG 검색.

## 아키텍처

- **스타일**: Modular Monolith (Spring Modulith 2.0.5)
- **모듈**: user, workspace, note, search, embedding, attachment, graph, common
- **모듈 간 통신**: 이벤트 기반 (직접 호출 금지)
- **트랜잭션 정책**: Strong Consistency(사용자 데이터) / Eventual Consistency(검색, 임베딩)
- **이벤트 안전**: Modulith Transactional Outbox (event_publication 테이블)

## 핵심 설계 결정 (ADR)

- ADR-001: Modular Monolith over MSA
- ADR-002: Hybrid Search with RRF (k=60)
- ADR-003: Content-Hash Embedding Cache (SHA-256, 80%+ 재사용)
- ADR-004: Offline-First with Drift + last_synced_content + 충돌 미해결 노트 잠금
- ADR-005: Modulith Transactional Outbox (이벤트 유실 방지)
- ADR-006: 워크스페이스별 점진적 재임베딩 + dual-model 검색
- ADR-007: ES Graceful Degradation (circuit breaker → pgvector fallback)

## 기술 스택

- Backend: Spring Boot 4.0.6 + Java 21
- Frontend: Flutter 3.24+
- DB: PostgreSQL 16 + pgvector 0.7+
- Search: Elasticsearch 8.x (nori analyzer)
- Cache: Redis 7.x
- MQ: Apache Kafka 3.7+ (KRaft, no ZooKeeper)
- Storage: MinIO (S3-compatible)
- Embedding: OpenAI (primary) + Ollama (fallback)
- Observability: OpenTelemetry + Grafana Tempo + Prometheus + Grafana

## 코딩 규칙

### Backend (Java/Spring)

- `@ApplicationModule` 경계 엄격 준수
- 모듈 간 이벤트만 사용, 직접 의존 금지
- `@PreAuthorize("@workspaceGuard.canEdit(#wsId, authentication)")` 모든 PATCH/DELETE에 적용
- Kafka consumer는 반드시 `processed_events` 멱등성 패턴 적용
- DLQ: ExponentialBackOff 1s→30s, 2min 수명
- RRF 병합 후 metadata는 `WHERE id IN (...)` batch fetch (N+1 금지)
- 테스트: JUnit 5 + Testcontainers (mock DB 금지, 실제 인프라 사용)

### Frontend (Flutter/Dart)

- Drift(SQLite)로 오프라인 우선 설계
- `last_synced_content` 컬럼으로 3-way merge base 보장
- 충돌 미해결 노트는 수정 잠금 (데이터 손실 방지)
- Widget dispose 시 리소스 해제 필수

### Git

- Conventional Commits: `feat(module): description`
- Branch: `feature/`, `fix/`, `refactor/`, `release/`
- PR: Squash and Merge, 최소 1 Approve
- Pre-commit: conventional-pre-commit + secrets-check

## 테스트

- 단위 테스트: JUnit 5 + Mockito (Service 로직)
- 통합 테스트: Testcontainers (PostgreSQL, ES, Kafka, Redis, MinIO)
- E2E: Flutter Integration Test
- 아키텍처 테스트: `@ApplicationModuleTest` (모듈 의존성 위반 검출)
- 커버리지 목표: Backend ≥ 80%, Frontend ≥ 70%

## 검색 파이프라인

```
노트 저장 → Kafka note.created
  → [es-indexer] ES 인덱싱 (nori)
  → [embedding-worker] 청킹(800~1024 tokens) → SHA-256 캐시 → 벡터 저장

검색: ES keyword + pgvector semantic → RRF(k=60) 병합 → batch fetch metadata
ES 장애 시: circuit breaker → pgvector-only fallback
```

## 환경

- 로컬: docker-compose.yml (PG, ES, Redis, Kafka, MinIO, Apicurio, OTel, Tempo, Prometheus, Grafana, Ollama)
- Profile: local / dev / staging / prod
- 샘플링: local=100%, prod=10%

## 프로젝트 문서

Wiki: https://github.com/Public-Project-Area-Oragans/mf/wiki

17종 산출물 문서가 docs/ 폴더와 Wiki에 동기화되어 있음.

## Design System

Always read DESIGN.md before making any visual or UI decisions.
All font choices, colors, spacing, and aesthetic direction are defined there.
Do not deviate without explicit user approval.
In QA mode, flag any code that doesn't match DESIGN.md.

## Skill routing

When the user's request matches an available skill, invoke it via the Skill tool. When in doubt, invoke the skill.

Key routing rules:
- Product ideas/brainstorming → invoke /office-hours
- Strategy/scope → invoke /plan-ceo-review
- Architecture → invoke /plan-eng-review
- Design system/plan review → invoke /design-consultation or /plan-design-review
- Full review pipeline → invoke /autoplan
- Bugs/errors → invoke /investigate
- QA/testing site behavior → invoke /qa or /qa-only
- Code review/diff check → invoke /review
- Visual polish → invoke /design-review
- Ship/deploy/PR → invoke /ship or /land-and-deploy
- Save progress → invoke /context-save
- Resume context → invoke /context-restore
