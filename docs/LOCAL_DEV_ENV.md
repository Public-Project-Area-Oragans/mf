# Local Dev Environment — 로컬 개발 환경

> 4주 sprint 동안 개발자가 로컬에서 4개 서비스를 띄우고 통합 테스트할 수 있는 환경.

## 1. 개별 서비스 로컬 실행 (1 서비스만 띄울 때)

각 repo의 `docker-compose.yml`로 의존성만 띄우고, 서비스 자체는 IDE에서 실행.

```bash
# 예: mindflow-core 작업 시
cd mindflow-core
docker compose up -d   # PG, Redis, Kafka, Schema Registry, ES, MinIO, Ollama
./gradlew bootRun --args='--spring.profiles.active=local'
```

## 2. 전체 통합 환경 (4 서비스 + Frontend 동시)

별도 디렉토리 (예: `mindflow-local-stack`)에서 docker-compose로 모든 서비스 빌드 + 실행.

### docker-compose.full.yml

```yaml
# mindflow-local-stack/docker-compose.full.yml
services:
  # === 데이터 인프라 ===
  postgres:
    image: pgvector/pgvector:pg16
    environment:
      POSTGRES_DB: mindflow
      POSTGRES_USER: mindflow
      POSTGRES_PASSWORD: mindflow_local
    ports: ["5432:5432"]
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U mindflow"]
      interval: 5s
      retries: 10

  redis:
    image: redis:7-alpine
    ports: ["6379:6379"]
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s

  kafka:
    image: confluentinc/cp-kafka:7.6.0
    environment:
      KAFKA_NODE_ID: 1
      KAFKA_PROCESS_ROLES: 'broker,controller'
      KAFKA_LISTENERS: PLAINTEXT://kafka:9092,CONTROLLER://kafka:9093
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092,INTERNAL://kafka:29092
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: 'PLAINTEXT:PLAINTEXT,CONTROLLER:PLAINTEXT,INTERNAL:PLAINTEXT'
      KAFKA_INTER_BROKER_LISTENER_NAME: INTERNAL
      KAFKA_CONTROLLER_QUORUM_VOTERS: 1@kafka:9093
      KAFKA_CONTROLLER_LISTENER_NAMES: CONTROLLER
      CLUSTER_ID: 'MkU3OEVBNTcwNTJENDM2Qk'
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_MIN_ISR: 1
    ports: ["9092:9092"]

  schema-registry:
    image: confluentinc/cp-schema-registry:7.6.0
    depends_on: [kafka]
    environment:
      SCHEMA_REGISTRY_HOST_NAME: schema-registry
      SCHEMA_REGISTRY_KAFKASTORE_BOOTSTRAP_SERVERS: kafka:29092
      SCHEMA_REGISTRY_LISTENERS: http://0.0.0.0:8081
    ports: ["8081:8081"]

  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.15.0
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=false
      - "ES_JAVA_OPTS=-Xms512m -Xmx512m"
    ports: ["9200:9200"]
    volumes:
      - es_data:/usr/share/elasticsearch/data

  minio:
    image: minio/minio
    command: server /data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: minioadmin
    ports: ["9000:9000", "9001:9001"]
    volumes:
      - minio_data:/data

  ollama:
    image: ollama/ollama
    ports: ["11434:11434"]
    volumes:
      - ollama_data:/root/.ollama

  # === Observability ===
  otel-collector:
    image: otel/opentelemetry-collector-contrib:latest
    command: ["--config=/etc/otel-collector-config.yml"]
    volumes:
      - ./otel-collector-config.yml:/etc/otel-collector-config.yml
    ports: ["4317:4317"]

  tempo:
    image: grafana/tempo:latest
    command: ["-config.file=/etc/tempo.yml"]
    volumes:
      - ./tempo.yml:/etc/tempo.yml
    ports: ["3200:3200"]

  prometheus:
    image: prom/prometheus:latest
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
    ports: ["9090:9090"]

  grafana:
    image: grafana/grafana:latest
    environment:
      GF_SECURITY_ADMIN_PASSWORD: admin
    ports: ["3000:3000"]
    volumes:
      - ./grafana/provisioning:/etc/grafana/provisioning

  # === MindFlow 서비스 ===
  mindflow-identity:
    build: ../mindflow-identity
    environment:
      SPRING_PROFILES_ACTIVE: local
      DB_HOST: postgres
      KAFKA_BROKERS: kafka:29092
      SCHEMA_REGISTRY_URL: http://schema-registry:8081
      REDIS_HOST: redis
      OTEL_EXPORTER_OTLP_ENDPOINT: http://otel-collector:4317
      SYSTEM_ADMIN_EMAILS: admin@mindflow.local
    ports: ["8081:8080"]
    depends_on: [postgres, kafka, schema-registry, redis]

  mindflow-core:
    build: ../mindflow-core
    environment:
      SPRING_PROFILES_ACTIVE: local
      DB_HOST: postgres
      KAFKA_BROKERS: kafka:29092
      SCHEMA_REGISTRY_URL: http://schema-registry:8081
      ES_HOST: elasticsearch
      REDIS_HOST: redis
      S3_ENDPOINT: http://minio:9000
      OPENAI_API_KEY: ${OPENAI_API_KEY:-}
      OLLAMA_BASE_URL: http://ollama:11434
      OTEL_EXPORTER_OTLP_ENDPOINT: http://otel-collector:4317
    ports: ["8082:8080", "8083:8081"]
    depends_on: [postgres, kafka, schema-registry, elasticsearch, minio, ollama]

  mindflow-notification:
    build: ../mindflow-notification
    environment:
      SPRING_PROFILES_ACTIVE: local
      DB_HOST: postgres
      KAFKA_BROKERS: kafka:29092
      SCHEMA_REGISTRY_URL: http://schema-registry:8081
      AWS_SES_REGION: ap-northeast-2   # 또는 mock
    ports: ["8084:8080"]
    depends_on: [postgres, kafka, schema-registry]

  mindflow-bff:
    build: ../mindflow-bff
    environment:
      SPRING_PROFILES_ACTIVE: local
      BFF_CORE_URL: http://mindflow-core:8080
      BFF_IDENTITY_URL: http://mindflow-identity:8080
      JWT_PUBLIC_KEY_PATH: /secrets/jwt-public.pem
      OTEL_EXPORTER_OTLP_ENDPOINT: http://otel-collector:4317
    ports: ["8080:8080"]
    depends_on: [mindflow-core, mindflow-identity]
    volumes:
      - ./secrets:/secrets:ro

  mindflow-frontend-web:
    build:
      context: ../mindflow-frontend
      dockerfile: Dockerfile.web
    ports: ["80:80"]
    depends_on: [mindflow-bff]

volumes:
  postgres_data:
  es_data:
  minio_data:
  ollama_data:
```

## 3. 시작 명령

```bash
# 환경변수 파일 생성
cat > .env <<EOF
OPENAI_API_KEY=sk-...
EOF

# JWT keypair 생성 (1회)
mkdir -p secrets
openssl genpkey -algorithm RSA -out secrets/jwt-private.pem -pkeyopt rsa_keygen_bits:2048
openssl rsa -pubout -in secrets/jwt-private.pem -out secrets/jwt-public.pem

# 모든 서비스 빌드 + 시작
docker compose -f docker-compose.full.yml up -d --build

# 로그 확인
docker compose -f docker-compose.full.yml logs -f mindflow-core
```

## 4. 접속 정보

| 서비스 | URL |
|--------|-----|
| Frontend Web | http://localhost |
| BFF | http://localhost:8080 |
| Identity | http://localhost:8081 |
| Core | http://localhost:8082 (HTTP), :8083 (WebSocket) |
| Notification | http://localhost:8084 |
| PostgreSQL | localhost:5432 |
| Redis | localhost:6379 |
| Kafka | localhost:9092 |
| Schema Registry | http://localhost:8081 |
| Elasticsearch | http://localhost:9200 |
| MinIO Console | http://localhost:9001 |
| Ollama | http://localhost:11434 |
| Grafana | http://localhost:3000 (admin/admin) |
| Tempo | http://localhost:3200 (Grafana 데이터소스) |
| Prometheus | http://localhost:9090 |

## 5. 첫 사용자 가입 + 노트 작성 시나리오

```bash
# 회원가입
curl -X POST http://localhost:8081/api/v1/auth/signup \
  -H 'Content-Type: application/json' \
  -d '{"email":"admin@mindflow.local","password":"SecureP@ss1!"}'

# 응답에서 accessToken 추출 → 환경변수
TOKEN="..."

# 노트 생성 (BFF 경유)
curl -X POST http://localhost:8080/api/v1/web/notes \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"workspaceId":1,"title":"첫 노트","content":"# Hello\n\n[[wiki-link]] 테스트"}'

# 검색
curl -G http://localhost:8080/api/v1/web/search/hybrid \
  -H "Authorization: Bearer $TOKEN" \
  --data-urlencode "q=첫 노트"
```

## 6. 메모리 / 성능 요구사항

11 컨테이너 + 4 서비스 = 약 **15 컨테이너**. 권장:
- **CPU**: 8 코어 이상
- **RAM**: **16 GB 이상** (Java 4 서비스 × 1GB + ES 512MB + Kafka 1GB + 나머지)
- **Disk**: 20 GB free (이미지 + 볼륨)

8GB RAM PC에서는:
- Ollama 빼기 (`docker compose stop ollama`)
- Elasticsearch heap 256MB로 조정
- 4 서비스 중 작업 안 하는 것 stop

## 7. Profile 차이 (local vs dev/staging/prod)

`application-local.yml`:
- 모든 외부 의존성을 docker-compose 호스트 사용 (`postgres`, `kafka`, `redis` 등)
- `auto.register.schemas: true` (개발 편의 — Schema Registry에 자동 등록)
- 트레이싱 샘플링 100%
- DEBUG 로그 레벨

`application-dev.yml`:
- AWS 의존성 사용 (RDS, MSK)
- `auto.register.schemas: false` (Schema Registry는 mindflow-shared CI에서만 등록)
- 트레이싱 샘플링 100%

`application-prod.yml`:
- AWS 의존성 사용
- 트레이싱 샘플링 10%
- INFO 로그 레벨
- HikariCP max pool 50

## 8. 정리 명령

```bash
# 모든 컨테이너 중지
docker compose -f docker-compose.full.yml down

# 볼륨까지 모두 삭제 (DB 초기화)
docker compose -f docker-compose.full.yml down -v
```
