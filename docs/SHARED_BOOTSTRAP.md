# Shared Bootstrap — mindflow-shared (Avro + Java 라이브러리)

## 1. 디렉토리 구조

```
mindflow-shared/
├── .github/workflows/
│   ├── compatibility-check.yml   — PR 시 Avro 호환성 체크
│   └── publish.yml                — main merge 시 Schema Registry 등록 + Maven publish
├── avro/                          — Avro 스키마 (.avsc)
│   ├── note.created.v1.avsc
│   ├── note.updated.v1.avsc
│   ├── note.deleted.v1.avsc
│   ├── attachment.uploaded.v1.avsc
│   ├── auth.signup.v1.avsc
│   ├── admin.user.suspended.v1.avsc
│   ├── admin.user.activated.v1.avsc
│   ├── workspace.created.v1.avsc
│   ├── workspace.member.added.v1.avsc
│   ├── workspace.member.removed.v1.avsc
│   └── workspace.member.role.changed.v1.avsc
├── src/main/java/com/mindflow/shared/
│   ├── types/                     — ID, Money, Pageable, Result
│   ├── exceptions/                — BusinessException 등
│   ├── events/                    — Outbox/Inbox 헬퍼
│   ├── jwt/                       — JwtVerifier (4 서비스 공유)
│   └── package-info.java
├── build.gradle.kts
├── settings.gradle.kts
├── README.md
└── .gitignore
```

## 2. build.gradle.kts

```kotlin
plugins {
    `java-library`
    `maven-publish`
    id("com.github.davidmc24.gradle.plugin.avro") version "1.9.1"
}

group = "com.mindflow"
version = "0.1.0-SNAPSHOT"

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
    withJavadocJar()
    withSourcesJar()
}

repositories {
    mavenCentral()
    maven { url = uri("https://packages.confluent.io/maven/") }
}

dependencies {
    api("org.apache.avro:avro:1.12.0")
    api("io.confluent:kafka-avro-serializer:7.6.0")

    // JWT
    api("io.jsonwebtoken:jjwt-api:0.12.6")
    runtimeOnly("io.jsonwebtoken:jjwt-impl:0.12.6")
    runtimeOnly("io.jsonwebtoken:jjwt-jackson:0.12.6")

    // Validation
    api("jakarta.validation:jakarta.validation-api:3.1.0")

    compileOnly("org.projectlombok:lombok")
    annotationProcessor("org.projectlombok:lombok")

    testImplementation("org.junit.jupiter:junit-jupiter:5.10.0")
}

avro {
    fieldVisibility.set("PRIVATE")
    setCreateSetters(false)
}

sourceSets {
    main {
        java {
            srcDirs("$buildDir/generated-main-avro-java")
        }
    }
}

publishing {
    publications {
        create<MavenPublication>("maven") {
            from(components["java"])
            pom {
                name.set("mindflow-shared")
                description.set("MindFlow 공통 라이브러리 (Avro 스키마 + Java 타입 + JWT 검증)")
            }
        }
    }
    repositories {
        maven {
            name = "GitHubPackages"
            url = uri("https://maven.pkg.github.com/Public-Project-Area-Oragans/mindflow-shared")
            credentials {
                username = System.getenv("GITHUB_ACTOR")
                password = System.getenv("GITHUB_TOKEN")
            }
        }
    }
}

tasks.withType<Test> { useJUnitPlatform() }
```

## 3. Avro 스키마 예시

### note.created.v1.avsc

```json
{
  "namespace": "com.mindflow.events",
  "type": "record",
  "name": "NoteCreated",
  "version": 1,
  "fields": [
    { "name": "eventId", "type": "string", "doc": "UUID, Inbox dedup용" },
    { "name": "occurredAt", "type": { "type": "long", "logicalType": "timestamp-millis" } },
    { "name": "traceId", "type": "string", "doc": "OpenTelemetry trace ID" },
    { "name": "noteId", "type": "long" },
    { "name": "workspaceId", "type": "long" },
    { "name": "title", "type": "string" },
    { "name": "slug", "type": "string" },
    { "name": "authorId", "type": "long" },
    { "name": "wordCount", "type": "int" },
    { "name": "contentHash", "type": "string", "doc": "SHA-256, 임베딩 캐시 키" }
  ]
}
```

### admin.user.suspended.v1.avsc

```json
{
  "namespace": "com.mindflow.events",
  "type": "record",
  "name": "AdminUserSuspended",
  "version": 1,
  "fields": [
    { "name": "eventId", "type": "string" },
    { "name": "occurredAt", "type": { "type": "long", "logicalType": "timestamp-millis" } },
    { "name": "traceId", "type": "string" },
    { "name": "actorUserId", "type": "long", "doc": "정지를 수행한 SYSTEM_ADMIN" },
    { "name": "targetUserId", "type": "long", "doc": "정지된 사용자" },
    { "name": "reason", "type": ["null", "string"], "default": null }
  ]
}
```

### auth.signup.v1.avsc

```json
{
  "namespace": "com.mindflow.events",
  "type": "record",
  "name": "AuthSignup",
  "version": 1,
  "fields": [
    { "name": "eventId", "type": "string" },
    { "name": "occurredAt", "type": { "type": "long", "logicalType": "timestamp-millis" } },
    { "name": "traceId", "type": "string" },
    { "name": "userId", "type": "long" },
    { "name": "email", "type": "string" },
    { "name": "workspaceId", "type": "long", "doc": "자동 생성된 개인 워크스페이스" }
  ]
}
```

> 나머지 8개 스키마(`note.updated`, `note.deleted`, `attachment.uploaded`, `admin.user.activated`, `workspace.created`, `workspace.member.added/removed/role.changed`)도 같은 패턴으로 작성. **모든 이벤트는 `eventId`, `occurredAt`, `traceId` 필드 공통**.

## 4. JWT Verifier (Java 라이브러리)

```java
// src/main/java/com/mindflow/shared/jwt/JwtVerifier.java
package com.mindflow.shared.jwt;

import io.jsonwebtoken.Jwts;
import io.jsonwebtoken.Claims;
import java.security.PublicKey;
import java.util.List;

public class JwtVerifier {

    private final PublicKey publicKey;
    private final String issuer;

    public JwtVerifier(PublicKey publicKey, String issuer) {
        this.publicKey = publicKey;
        this.issuer = issuer;
    }

    public Claims verify(String token) {
        return Jwts.parser()
            .verifyWith(publicKey)
            .requireIssuer(issuer)
            .build()
            .parseSignedClaims(token)
            .getPayload();
    }

    public boolean canEdit(Claims claims, Long workspaceId) {
        var workspaces = claims.get("workspaces", List.class);
        return workspaces.stream()
            .filter(ws -> ws instanceof java.util.Map)
            .map(ws -> (java.util.Map<String, Object>) ws)
            .anyMatch(ws -> Long.valueOf(ws.get("id").toString()).equals(workspaceId)
                && (ws.get("role").equals("OWNER") || ws.get("role").equals("EDITOR")));
    }

    public boolean isSystemAdmin(Claims claims) {
        var user = claims.get("user", java.util.Map.class);
        return Boolean.TRUE.equals(user.get("isSystemAdmin"));
    }
}
```

## 5. 호환성 체크 워크플로

```yaml
# .github/workflows/compatibility-check.yml
name: Schema Compatibility Check

on:
  pull_request:
    paths: ['avro/**']

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Install Schema Registry CLI
        run: |
          curl -sL https://github.com/confluentinc/schema-registry/releases/download/v7.6.0/confluent-schema-registry-7.6.0.tar.gz | tar xz
      - name: Check BACKWARD_TRANSITIVE
        env:
          SCHEMA_REGISTRY_URL: ${{ secrets.SCHEMA_REGISTRY_URL }}
          API_KEY: ${{ secrets.SCHEMA_REGISTRY_API_KEY }}
          API_SECRET: ${{ secrets.SCHEMA_REGISTRY_API_SECRET }}
        run: |
          for schema in avro/*.avsc; do
            subject=$(basename "$schema" .avsc)
            curl -X POST -H "Content-Type: application/vnd.schemaregistry.v1+json" \
              -u "$API_KEY:$API_SECRET" \
              --data @- "$SCHEMA_REGISTRY_URL/compatibility/subjects/$subject/versions/latest" \
              < <(jq -Rs --arg s "$(cat $schema)" '{schema: $s, schemaType: "AVRO"}' /dev/null)
          done
```

## 6. 사용 예시 (mindflow-core build.gradle.kts에서)

```kotlin
dependencies {
    implementation("com.mindflow:shared:0.1.0-SNAPSHOT") {
        // Avro 자동 생성 클래스 사용 가능: com.mindflow.events.NoteCreated 등
    }
}
```

## 7. 스키마 진화 규칙 (재확인)

- ✅ 새 필드 추가 + `default` 명시
- ❌ 기존 필드 삭제
- ❌ 타입 변경
- 호환 불가 변경: 새 토픽 (`note.created.v2.avsc`) + 점진적 마이그레이션
