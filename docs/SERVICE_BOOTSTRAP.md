# Service Bootstrap — Spring Boot + Modulith 4 서비스

> 4개 서비스 (mindflow-core, mindflow-identity, mindflow-notification, mindflow-bff) 공통 skeleton.
> 서비스마다 모듈 패키지 구조와 의존성만 다르고, 빌드/배포 골격은 동일.

## 1. 디렉토리 구조

```
mindflow-{service}/
├── .github/workflows/
│   ├── ci.yml              — 빌드 + 테스트 + ECR + GitOps + Mirror
│   └── pr-check.yml        — PR 시 빌드 + 테스트만
├── src/
│   ├── main/
│   │   ├── java/com/mindflow/{service}/
│   │   │   ├── {module1}/   — Modulith 모듈
│   │   │   ├── {module2}/
│   │   │   ├── ...
│   │   │   ├── common/      — Outbox, 공통 설정
│   │   │   └── Mindflow{Service}Application.java
│   │   └── resources/
│   │       ├── application.yml
│   │       ├── application-local.yml
│   │       ├── application-dev.yml
│   │       ├── application-staging.yml
│   │       ├── application-prod.yml
│   │       └── db/migration/   — Flyway
│   └── test/
│       └── java/com/mindflow/{service}/
├── Dockerfile
├── build.gradle.kts
├── settings.gradle.kts
├── gradle/wrapper/
├── gradle.properties
├── docker-compose.yml      — 로컬 의존성
├── README.md
└── .gitignore
```

## 2. build.gradle.kts (mindflow-core 예시)

```kotlin
plugins {
    java
    id("org.springframework.boot") version "4.0.6"
    id("io.spring.dependency-management") version "1.1.6"
    id("com.github.davidmc24.gradle.plugin.avro") version "1.9.1"
}

group = "com.mindflow"
version = "0.1.0-SNAPSHOT"

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}

repositories {
    mavenCentral()
    maven { url = uri("https://packages.confluent.io/maven/") }
}

extra["springModulithVersion"] = "2.0.5"

dependencies {
    // Spring Boot core
    implementation("org.springframework.boot:spring-boot-starter-web")
    implementation("org.springframework.boot:spring-boot-starter-webflux")
    implementation("org.springframework.boot:spring-boot-starter-websocket")
    implementation("org.springframework.boot:spring-boot-starter-data-jpa")
    implementation("org.springframework.boot:spring-boot-starter-data-redis")
    implementation("org.springframework.boot:spring-boot-starter-security")
    implementation("org.springframework.boot:spring-boot-starter-actuator")
    implementation("org.springframework.boot:spring-boot-starter-validation")

    // Spring Modulith
    implementation("org.springframework.modulith:spring-modulith-starter-core")
    implementation("org.springframework.modulith:spring-modulith-starter-jpa")
    implementation("org.springframework.modulith:spring-modulith-events-kafka")
    implementation("org.springframework.modulith:spring-modulith-events-jdbc")
    testImplementation("org.springframework.modulith:spring-modulith-starter-test")

    // Kafka + Avro + Schema Registry
    implementation("org.springframework.kafka:spring-kafka")
    implementation("io.confluent:kafka-avro-serializer:7.6.0")
    implementation("io.confluent:kafka-schema-registry-client:7.6.0")

    // Resilience
    implementation("io.github.resilience4j:resilience4j-spring-boot3:2.2.0")

    // Rate limiting
    implementation("com.bucket4j:bucket4j-redis:8.10.1")

    // Database
    implementation("org.postgresql:postgresql")
    implementation("org.flywaydb:flyway-core")
    implementation("org.flywaydb:flyway-database-postgresql")
    implementation("com.pgvector:pgvector:0.1.6")  // mindflow-core만

    // Search (mindflow-core만)
    implementation("co.elastic.clients:elasticsearch-java:8.15.0")

    // S3 / MinIO (mindflow-core만)
    implementation("software.amazon.awssdk:s3:2.27.0")
    implementation("net.coobird:thumbnailator:0.4.20")

    // OpenTelemetry
    implementation("io.micrometer:micrometer-tracing-bridge-otel")
    implementation("io.opentelemetry:opentelemetry-exporter-otlp")

    // OpenAI client (mindflow-core만)
    implementation("com.openai:openai-java:0.6.0")

    // mindflow-shared
    implementation("com.mindflow:shared:0.1.0-SNAPSHOT")

    // Lombok
    compileOnly("org.projectlombok:lombok")
    annotationProcessor("org.projectlombok:lombok")

    // Test
    testImplementation("org.springframework.boot:spring-boot-starter-test")
    testImplementation("org.springframework.kafka:spring-kafka-test")
    testImplementation("org.springframework.security:spring-security-test")
    testImplementation("org.testcontainers:junit-jupiter")
    testImplementation("org.testcontainers:postgresql")
    testImplementation("org.testcontainers:elasticsearch")
    testImplementation("org.testcontainers:kafka")
    testImplementation("org.testcontainers:minio")
}

dependencyManagement {
    imports {
        mavenBom("org.springframework.modulith:spring-modulith-bom:${property("springModulithVersion")}")
    }
}

tasks.withType<Test> {
    useJUnitPlatform()
    systemProperty("spring.profiles.active", "test")
}

// JaCoCo 커버리지 80% gate
tasks.jacocoTestCoverageVerification {
    violationRules {
        rule {
            limit {
                minimum = "0.80".toBigDecimal()
            }
        }
    }
}
```

### 서비스별 의존성 차이

| 서비스 | 추가 의존성 | 제외 |
|--------|---------|------|
| mindflow-core | pgvector, ES client, S3, OpenAI, Thumbnailator | (모두 포함) |
| mindflow-identity | jjwt-api/jjwt-impl/jjwt-jackson, BCrypt | pgvector, ES, S3, OpenAI, Thumbnailator |
| mindflow-notification | AWS SES SDK, Firebase Admin SDK | pgvector, ES, S3, OpenAI |
| mindflow-bff | OpenFeign or WebClient | pgvector, ES, S3, OpenAI, Thumbnailator (BFF는 데이터 직접 접근 X) |

## 3. settings.gradle.kts

```kotlin
rootProject.name = "mindflow-core"   // 서비스마다 변경
```

## 4. application.yml (공통, mindflow-core 예시)

```yaml
spring:
  application:
    name: mindflow-core
  profiles:
    active: ${SPRING_PROFILES_ACTIVE:local}

  datasource:
    url: jdbc:postgresql://${DB_HOST:localhost}:${DB_PORT:5432}/${DB_NAME:mindflow}
    username: ${DB_USER:mindflow}
    password: ${DB_PASSWORD:mindflow_local}
    hikari:
      maximum-pool-size: 20
      minimum-idle: 5

  jpa:
    properties:
      hibernate:
        dialect: org.hibernate.dialect.PostgreSQLDialect
        jdbc:
          time_zone: UTC
    open-in-view: false

  flyway:
    enabled: true
    baseline-on-migrate: true
    locations: classpath:db/migration

  data:
    redis:
      host: ${REDIS_HOST:localhost}
      port: ${REDIS_PORT:6379}

  kafka:
    bootstrap-servers: ${KAFKA_BROKERS:localhost:9092}
    properties:
      schema.registry.url: ${SCHEMA_REGISTRY_URL:http://localhost:8081}
      auto.register.schemas: false
      use.latest.version: true
    producer:
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: io.confluent.kafka.serializers.KafkaAvroSerializer
      acks: all
      retries: 3
    consumer:
      group-id: mindflow-core
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: io.confluent.kafka.serializers.KafkaAvroDeserializer
      properties:
        specific.avro.reader: true
        isolation.level: read_committed

  modulith:
    events:
      republish-outstanding-events-on-restart: true
      jdbc:
        schema-initialization:
          enabled: true

server:
  port: 8080
  shutdown: graceful

management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus
  metrics:
    tags:
      service: mindflow-core
  tracing:
    sampling:
      probability: ${OTEL_TRACES_SAMPLER_ARG:0.1}
  otlp:
    tracing:
      endpoint: ${OTEL_EXPORTER_OTLP_ENDPOINT:http://localhost:4317}

mindflow:
  jwt:
    public-key-path: ${JWT_PUBLIC_KEY_PATH:classpath:jwt-public.pem}
    issuer: ${JWT_ISSUER:https://api.mindflow.app}
  embedding:
    provider: ${EMBEDDING_PROVIDER:openai}
    openai:
      api-key: ${OPENAI_API_KEY:}
      model: ${OPENAI_EMBEDDING_MODEL:text-embedding-3-small}
      dimensions: ${EMBEDDING_DIMENSIONS:1536}
    ollama:
      base-url: ${OLLAMA_BASE_URL:http://localhost:11434}
      model: ${OLLAMA_MODEL:nomic-embed-text}
  rag:
    llm-provider: ${RAG_LLM_PROVIDER:openai}
    llm-model: ${RAG_LLM_MODEL:gpt-4o-mini}
    top-n: ${RAG_TOP_N:5}
    rate-limit-per-min: ${RAG_RATE_LIMIT_PER_MIN:30}
  collab:
    lock-ttl-seconds: ${COLLAB_LOCK_TTL_SECONDS:5}
  storage:
    s3:
      bucket: ${S3_BUCKET_ATTACHMENTS:mindflow-attachments-local}
      endpoint: ${S3_ENDPOINT:http://localhost:9000}

resilience4j:
  circuitbreaker:
    instances:
      elasticsearch:
        failureRateThreshold: 50
        waitDurationInOpenState: 30s
        slidingWindowSize: 10
      openai:
        failureRateThreshold: 50
        waitDurationInOpenState: 60s
```

## 5. Main Application Class

```java
package com.mindflow.core;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.modulith.Modulithic;

@SpringBootApplication
@Modulithic(systemName = "mindflow-core")   // 서비스마다 변경
public class MindflowCoreApplication {
    public static void main(String[] args) {
        SpringApplication.run(MindflowCoreApplication.class, args);
    }
}
```

## 6. Dockerfile (multi-stage + layer extraction)

```dockerfile
# Stage 1: Build
FROM eclipse-temurin:21-jdk AS builder
WORKDIR /app
COPY gradle/ gradle/
COPY gradlew build.gradle.kts settings.gradle.kts ./
RUN ./gradlew dependencies --no-daemon
COPY src/ src/
RUN ./gradlew bootJar --no-daemon
RUN java -Djarmode=layertools -jar build/libs/*.jar extract --destination extracted

# Stage 2: Run (layered)
FROM eclipse-temurin:21-jre
WORKDIR /app

COPY --from=builder /app/extracted/dependencies/ ./
COPY --from=builder /app/extracted/spring-boot-loader/ ./
COPY --from=builder /app/extracted/snapshot-dependencies/ ./
COPY --from=builder /app/extracted/application/ ./

EXPOSE 8080
HEALTHCHECK --interval=10s --timeout=3s --start-period=30s --retries=3 \
  CMD wget --quiet --tries=1 --spider http://localhost:8080/actuator/health || exit 1

ENTRYPOINT ["java", "-XX:+UseZGC", "-XX:+ZGenerational", "org.springframework.boot.loader.launch.JarLauncher"]
```

## 7. 모듈 패키지 구조 (Spring Modulith)

각 서비스의 모듈은 `package-info.java`로 경계를 선언:

```java
// src/main/java/com/mindflow/core/note/package-info.java
@org.springframework.modulith.ApplicationModule(
    displayName = "Note Module"
)
package com.mindflow.core.note;
```

### 서비스별 모듈

**mindflow-core**:
- `note/`, `search/`, `embedding/`, `rag/`, `collab/`, `graph/`, `attachment/`, `common/`

**mindflow-identity**:
- `user/`, `workspace/`, `auth/`, `admin/`, `common/`

**mindflow-notification**:
- `email/`, `push/`, `audit/`, `common/`

**mindflow-bff**:
- `client_api/`, `aggregation/`, `common/`

## 8. 로컬 docker-compose (서비스마다 동일)

```yaml
# mindflow-core/docker-compose.yml
services:
  postgres:
    image: pgvector/pgvector:pg16
    environment:
      POSTGRES_DB: mindflow
      POSTGRES_USER: mindflow
      POSTGRES_PASSWORD: mindflow_local
    ports: ["5432:5432"]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U mindflow"]
      interval: 10s
      retries: 5

  redis:
    image: redis:7-alpine
    ports: ["6379:6379"]

  kafka:
    image: confluentinc/cp-kafka:7.6.0
    environment:
      KAFKA_NODE_ID: 1
      KAFKA_PROCESS_ROLES: 'broker,controller'
      KAFKA_LISTENERS: PLAINTEXT://kafka:9092,CONTROLLER://kafka:9093
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092
      KAFKA_CONTROLLER_QUORUM_VOTERS: 1@kafka:9093
      KAFKA_CONTROLLER_LISTENER_NAMES: CONTROLLER
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: 'PLAINTEXT:PLAINTEXT,CONTROLLER:PLAINTEXT'
      CLUSTER_ID: 'MkU3OEVBNTcwNTJENDM2Qk'
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
    ports: ["9092:9092"]

  schema-registry:
    image: confluentinc/cp-schema-registry:7.6.0
    depends_on: [kafka]
    environment:
      SCHEMA_REGISTRY_HOST_NAME: schema-registry
      SCHEMA_REGISTRY_KAFKASTORE_BOOTSTRAP_SERVERS: kafka:9092
      SCHEMA_REGISTRY_LISTENERS: http://0.0.0.0:8081
    ports: ["8081:8081"]

  elasticsearch:    # mindflow-core만 필요
    image: docker.elastic.co/elasticsearch/elasticsearch:8.15.0
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=false
      - "ES_JAVA_OPTS=-Xms512m -Xmx512m"
    ports: ["9200:9200"]

  minio:    # mindflow-core만 필요
    image: minio/minio
    command: server /data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: minioadmin
    ports: ["9000:9000", "9001:9001"]

  ollama:    # mindflow-core 임베딩 폴백
    image: ollama/ollama
    ports: ["11434:11434"]
    volumes:
      - ollama_data:/root/.ollama

volumes:
  ollama_data:
```

## 9. .gitignore

```gitignore
# Gradle
.gradle/
build/
out/

# IDEA
.idea/
*.iml

# Eclipse
.classpath
.project
.settings/

# OS
.DS_Store
Thumbs.db

# Env
.env
.env.local
*.pem

# Logs
logs/
*.log

# Spring Boot
HELP.md
```

## 10. 첫 코드 작성 권장 순서 (Week 1)

1. README + Dockerfile + build.gradle.kts + settings.gradle.kts (skeleton)
2. Main class + application.yml + application-local.yml
3. 첫 모듈 한 개 (예: `note` for core, `auth` for identity)
   - `package-info.java` (Modulith 경계)
   - Domain entity (JPA)
   - Repository
   - Service
   - Controller
   - 통합 테스트 (Testcontainers)
4. Flyway V1__initial_schema.sql
5. 첫 PR 머지 → CI/CD 검증
6. 다음 모듈 진행
