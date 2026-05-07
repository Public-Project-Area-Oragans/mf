# Frontend Bootstrap — mindflow-frontend (Flutter Web + Mobile)

## 1. 디렉토리 구조

```
mindflow-frontend/
├── .github/workflows/
│   ├── build-web.yml        — Flutter Web → ECR → ArgoCD
│   ├── build-android.yml    — APK → Play Console (Post-MVP)
│   └── pr-check.yml
├── lib/
│   ├── main.dart
│   ├── app.dart                 — MaterialApp + GoRouter
│   ├── features/
│   │   ├── auth/                — 로그인, 회원가입
│   │   │   ├── domain/
│   │   │   ├── data/
│   │   │   └── presentation/
│   │   ├── note/                — 목록/편집/상세
│   │   ├── search/              — 하이브리드 검색 + RAG Q&A
│   │   ├── graph/               — Force-directed
│   │   ├── collab/              — Yjs awareness
│   │   ├── admin/               — Web 전용 (사용자 관리, 통계, 감사 로그)
│   │   ├── sync/                — Mobile (Drift + Outbox + 충돌 UI)
│   │   └── settings/
│   ├── core/
│   │   ├── api/                 — Dio + Retrofit (BFF 호출)
│   │   ├── drift/               — SQLite (Mobile 전용)
│   │   ├── theme/               — DESIGN.md 적용
│   │   ├── routing/             — GoRouter
│   │   └── jwt/                 — 토큰 저장 + 갱신
│   └── shared/
│       └── widgets/             — 재사용 위젯
├── test/
├── integration_test/            — E2E
├── web/                         — Flutter Web index.html
├── android/                     — Android 설정
├── pubspec.yaml
├── Dockerfile.web               — nginx + flutter build web
├── README.md
└── .gitignore
```

## 2. pubspec.yaml

```yaml
name: mindflow
description: MindFlow PKM 클라이언트
version: 0.1.0+1

environment:
  sdk: '>=3.4.0 <4.0.0'
  flutter: '>=3.24.0'

dependencies:
  flutter:
    sdk: flutter

  # 상태관리
  flutter_riverpod: ^2.5.1

  # 라우팅
  go_router: ^14.2.0

  # HTTP
  dio: ^5.4.3
  retrofit: ^4.1.0
  json_annotation: ^4.9.0

  # 로컬 DB (Mobile)
  drift: ^2.18.0
  sqlite3_flutter_libs: ^0.5.24
  path_provider: ^2.1.3
  path: ^1.9.0

  # 마크다운
  markdown_widget: ^2.3.2+6
  flutter_highlight: ^0.7.0

  # 그래프
  flutter_force_directed_graph: ^1.0.0

  # 충돌 UI (diff 시각화)
  diff_match_patch: ^0.4.1

  # Yjs 클라이언트 (검토 — y_dart 또는 직접 구현)
  # y_dart: ^0.x   # 또는 WebSocket + 자체 구현

  # 차트 (선택)
  fl_chart: ^0.68.0

  # JSON
  json_serializable: ^6.8.0

  # WebSocket (Yjs collab)
  web_socket_channel: ^3.0.0

  # 로컬 스토리지
  flutter_secure_storage: ^9.2.2

dev_dependencies:
  flutter_test:
    sdk: flutter
  integration_test:
    sdk: flutter
  flutter_lints: ^4.0.0
  build_runner: ^2.4.11
  drift_dev: ^2.18.0
  retrofit_generator: ^8.1.0

flutter:
  uses-material-design: true
  fonts:
    - family: Pretendard
      fonts:
        - asset: assets/fonts/Pretendard-Regular.otf
        - asset: assets/fonts/Pretendard-Medium.otf
          weight: 500
        - asset: assets/fonts/Pretendard-Bold.otf
          weight: 700
    - family: JetBrainsMono
      fonts:
        - asset: assets/fonts/JetBrainsMono-Regular.ttf
```

## 3. main.dart

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'app.dart';

void main() {
  runApp(const ProviderScope(child: MindFlowApp()));
}
```

## 4. app.dart

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'core/routing/router.dart';
import 'core/theme/theme.dart';

class MindFlowApp extends ConsumerWidget {
  const MindFlowApp({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final router = ref.watch(routerProvider);
    return MaterialApp.router(
      title: 'MindFlow',
      theme: lightTheme,
      darkTheme: darkTheme,
      themeMode: ThemeMode.system,
      routerConfig: router,
    );
  }
}
```

## 5. Theme (DESIGN.md 적용)

```dart
// core/theme/theme.dart
import 'package:flutter/material.dart';

const _primary = Color(0xFF3B82F6);   // Blue 500
const _lightBg = Color(0xFFFAFAF9);   // Stone 50
const _lightSurface = Color(0xFFFFFFFF);
const _darkBg = Color(0xFF171717);    // Neutral 900
const _darkSurface = Color(0xFF262626); // Neutral 800

ThemeData get lightTheme => ThemeData(
      useMaterial3: true,
      brightness: Brightness.light,
      colorScheme: ColorScheme.light(
        primary: _primary,
        surface: _lightSurface,
        onSurface: const Color(0xFF1C1917), // Stone 900
      ),
      scaffoldBackgroundColor: _lightBg,
      fontFamily: 'Pretendard',
      // ... 추가 설정 (DESIGN.md 참조)
    );

ThemeData get darkTheme => ThemeData(
      useMaterial3: true,
      brightness: Brightness.dark,
      colorScheme: ColorScheme.dark(
        primary: _primary,
        surface: _darkSurface,
        onSurface: const Color(0xFFE7E5E4), // Stone 200
      ),
      scaffoldBackgroundColor: _darkBg,
      fontFamily: 'Pretendard',
    );
```

## 6. API 클라이언트 (BFF 호출)

```dart
// core/api/api_client.dart
import 'package:dio/dio.dart';
import 'package:retrofit/retrofit.dart';

part 'api_client.g.dart';

@RestApi(baseUrl: 'https://api.mindflow.app/api/v1/web')
abstract class ApiClient {
  factory ApiClient(Dio dio) = _ApiClient;

  @GET('/notes/{id}')
  Future<NoteDetailResponse> getNoteDetail(@Path() int id);

  @POST('/auth/login')
  Future<AuthResponse> login(@Body() LoginRequest body);

  @GET('/search/hybrid')
  Future<SearchResponse> search(@Query('q') String query, @Query('size') int size);

  @POST('/rag/ask')
  Future<RagAnswer> ragAsk(@Body() RagRequest body);

  @GET('/admin/users')
  Future<AdminUsersResponse> adminListUsers(@Query('q') String? query);
}
```

## 7. Dockerfile.web (Flutter Web)

```dockerfile
FROM ghcr.io/cirruslabs/flutter:3.24.0 AS builder
WORKDIR /app
COPY pubspec.* ./
RUN flutter pub get
COPY . .
RUN flutter build web --release --web-renderer canvaskit

FROM nginx:alpine
COPY --from=builder /app/build/web /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
HEALTHCHECK --interval=10s --timeout=3s CMD wget --quiet --tries=1 --spider http://localhost/ || exit 1
```

## 8. nginx.conf

```nginx
server {
    listen 80;
    root /usr/share/nginx/html;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location ~* \.(js|css|png|jpg|jpeg|gif|ico|woff2?)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # 보안 헤더
    add_header X-Frame-Options "SAMEORIGIN";
    add_header X-Content-Type-Options "nosniff";
    add_header Referrer-Policy "strict-origin-when-cross-origin";
}
```

## 9. Mobile Drift 스키마 (오프라인 캐시)

```dart
// core/drift/database.dart
import 'package:drift/drift.dart';

part 'database.g.dart';

class Notes extends Table {
  IntColumn get id => integer().autoIncrement()();
  IntColumn get serverId => integer().nullable()();   // 동기화 후 부여
  IntColumn get workspaceId => integer()();
  TextColumn get title => text()();
  TextColumn get slug => text()();
  TextColumn get content => text()();
  TextColumn get lastSyncedContent => text().nullable()(); // 3-way merge base (라이트는 충돌 감지에만 사용)
  IntColumn get version => integer()();
  DateTimeColumn get updatedAt => dateTime()();
  BoolColumn get conflictUnresolved => boolean().withDefault(const Constant(false))();
}

class OutboxEvents extends Table {
  IntColumn get id => integer().autoIncrement()();
  TextColumn get action => text()();   // CREATED, UPDATED, DELETED
  IntColumn get noteId => integer()();
  TextColumn get payload => text()();  // JSON
  DateTimeColumn get queuedAt => dateTime()();
  IntColumn get retryCount => integer().withDefault(const Constant(0))();
}

@DriftDatabase(tables: [Notes, OutboxEvents])
class MindflowDatabase extends _$MindflowDatabase {
  MindflowDatabase(super.executor);

  @override
  int get schemaVersion => 1;
}
```

## 10. 첫 화면 작성 권장 순서 (Week 1)

1. main.dart + app.dart + theme + router (skeleton)
2. Auth 화면 (`SCR-C-AUTH-001`, `SCR-C-AUTH-002`)
3. Note 목록 (`SCR-C-NOTE-001`)
4. Note 편집기 (`SCR-C-NOTE-002`)
5. 검색 (`SCR-C-SEARCH-001`)
6. 그래프 (`SCR-C-GRAPH-001`)
7. **Mobile만**: Drift + Outbox + 충돌 UI (`SCR-M-SYNC-001`, `SCR-M-SYNC-002`)
8. **Web만**: Admin (`SCR-W-ADMIN-001`, `SCR-W-ADMIN-002`)
