# CI/CD Workflows — GitHub Actions 템플릿

> 4 서비스 (core/identity/notification/bff) + shared + frontend 각 repo에 적용할 GitHub Actions 워크플로.

## 1. Tier 1 서비스 ci.yml (core/identity/notification/bff 공통)

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main]
  workflow_dispatch:

env:
  AWS_REGION: ap-northeast-2
  ECR_REPOSITORY: mindflow-{service}    # 서비스마다 변경
  GITOPS_REPO: Public-Project-Area-Oragans/mindflow-gitops
  MIRROR_REPO: Public-Project-Area-Oragans/mindflow-mirror
  MIRROR_TARGET_BRANCH: {service}        # core, identity, notification, bff

jobs:
  test:
    name: Test + Verify Modulith
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          java-version: '21'
          distribution: 'temurin'
          cache: gradle
      - name: Build + Test (Testcontainers)
        run: ./gradlew build verifyModule jacocoTestReport
      - name: Coverage Gate (≥80%)
        run: ./gradlew jacocoTestCoverageVerification
      - name: Upload coverage
        uses: actions/upload-artifact@v4
        with:
          name: jacoco-report
          path: build/reports/jacoco/test/html/

  build-and-push:
    name: Build + Push to ECR
    needs: test
    runs-on: ubuntu-latest
    permissions:
      id-token: write   # OIDC for AWS
      contents: read
    outputs:
      image_tag: ${{ steps.build.outputs.image_tag }}
    steps:
      - uses: actions/checkout@v4
      - name: Configure AWS Credentials (OIDC)
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::${{ secrets.AWS_ACCOUNT_ID }}:role/github-actions-ecr-push
          aws-region: ${{ env.AWS_REGION }}
      - name: Login to ECR
        id: ecr
        uses: aws-actions/amazon-ecr-login@v2
      - name: Build + Push
        id: build
        env:
          ECR_REGISTRY: ${{ steps.ecr.outputs.registry }}
        run: |
          IMAGE_TAG=${GITHUB_SHA::8}
          docker build -t $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG .
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG
          echo "image_tag=$IMAGE_TAG" >> $GITHUB_OUTPUT

  update-gitops:
    name: Update GitOps (dev overlay)
    needs: build-and-push
    runs-on: ubuntu-latest
    steps:
      - name: Checkout gitops repo
        uses: actions/checkout@v4
        with:
          repository: ${{ env.GITOPS_REPO }}
          token: ${{ secrets.GITOPS_PAT }}
      - name: Update image tag
        run: |
          cd apps/{service}/overlays/dev
          sed -i "s|newTag:.*|newTag: ${{ needs.build-and-push.outputs.image_tag }}|" kustomization.yaml
          git config user.name "github-actions[bot]"
          git config user.email "actions@github.com"
          git add kustomization.yaml
          git commit -m "chore({service}): bump dev to ${{ needs.build-and-push.outputs.image_tag }}"
          git push

  mirror-sync:
    name: Sync to Mirror
    needs: build-and-push
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Push to mirror
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "actions@github.com"
          git remote add mirror https://x-access-token:${{ secrets.MIRROR_PAT }}@github.com/${{ env.MIRROR_REPO }}.git
          git push mirror main:${{ env.MIRROR_TARGET_BRANCH }} --force-with-lease
```

## 2. PR 체크 워크플로 (pr-check.yml)

```yaml
# .github/workflows/pr-check.yml
name: PR Check

on:
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          java-version: '21'
          distribution: 'temurin'
          cache: gradle
      - name: Build + Test
        run: ./gradlew build verifyModule
      - name: Lint (Checkstyle)
        run: ./gradlew checkstyleMain checkstyleTest

  security-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Trivy filesystem scan
        uses: aquasecurity/trivy-action@master
        with:
          scan-type: fs
          scan-ref: '.'
          format: sarif
          output: trivy-results.sarif
      - name: Upload SARIF
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: trivy-results.sarif

  size-label:
    runs-on: ubuntu-latest
    steps:
      - uses: codelytv/pr-size-labeler@v1
        with:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          xs_max_size: 10
          s_max_size: 100
          m_max_size: 500
          l_max_size: 1000
```

## 3. mindflow-shared 워크플로

### compatibility-check.yml (PR 시)

```yaml
name: Schema Compatibility Check

on:
  pull_request:
    paths: ['avro/**']

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Check BACKWARD_TRANSITIVE
        env:
          SCHEMA_REGISTRY_URL: ${{ secrets.SCHEMA_REGISTRY_URL }}
          API_KEY: ${{ secrets.SCHEMA_REGISTRY_API_KEY }}
          API_SECRET: ${{ secrets.SCHEMA_REGISTRY_API_SECRET }}
        run: |
          for schema in avro/*.avsc; do
            subject=$(basename "$schema" .avsc | tr '.' '_')-value
            response=$(curl -sX POST -H "Content-Type: application/vnd.schemaregistry.v1+json" \
              -u "$API_KEY:$API_SECRET" \
              --data @<(jq -Rs --arg s "$(cat $schema)" '{schema: $s, schemaType: "AVRO"}') \
              "$SCHEMA_REGISTRY_URL/compatibility/subjects/$subject/versions/latest")
            echo "$schema: $response"
            echo "$response" | jq -e '.is_compatible == true'
          done
```

### publish.yml (main merge 시)

```yaml
name: Publish Schema + Library

on:
  push:
    branches: [main]

jobs:
  register-schemas:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Register to Schema Registry
        env:
          SCHEMA_REGISTRY_URL: ${{ secrets.SCHEMA_REGISTRY_URL }}
          API_KEY: ${{ secrets.SCHEMA_REGISTRY_API_KEY }}
          API_SECRET: ${{ secrets.SCHEMA_REGISTRY_API_SECRET }}
        run: |
          for schema in avro/*.avsc; do
            subject=$(basename "$schema" .avsc | tr '.' '_')-value
            curl -X POST -H "Content-Type: application/vnd.schemaregistry.v1+json" \
              -u "$API_KEY:$API_SECRET" \
              --data @<(jq -Rs --arg s "$(cat $schema)" '{schema: $s, schemaType: "AVRO"}') \
              "$SCHEMA_REGISTRY_URL/subjects/$subject/versions"
          done

  publish-library:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          java-version: '21'
          distribution: 'temurin'
      - name: Publish to GitHub Packages
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: ./gradlew publish
```

## 4. mindflow-frontend 워크플로 (Web)

```yaml
# .github/workflows/build-web.yml
name: Build Web + Deploy

on:
  push:
    branches: [main]

env:
  AWS_REGION: ap-northeast-2
  ECR_REPOSITORY: mindflow-frontend-web

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      id-token: write
      contents: read
    steps:
      - uses: actions/checkout@v4
      - uses: subosito/flutter-action@v2
        with:
          flutter-version: '3.24.0'
          channel: 'stable'
          cache: true
      - name: Pub get
        run: flutter pub get
      - name: Generate
        run: dart run build_runner build --delete-conflicting-outputs
      - name: Test
        run: flutter test --coverage
      - name: Build Web
        run: flutter build web --release --web-renderer canvaskit

      - name: Configure AWS
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::${{ secrets.AWS_ACCOUNT_ID }}:role/github-actions-ecr-push
          aws-region: ${{ env.AWS_REGION }}
      - name: Login to ECR
        id: ecr
        uses: aws-actions/amazon-ecr-login@v2
      - name: Build + Push (nginx)
        env:
          ECR_REGISTRY: ${{ steps.ecr.outputs.registry }}
        run: |
          IMAGE_TAG=${GITHUB_SHA::8}
          docker build -f Dockerfile.web -t $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG .
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG

      - name: Update gitops
        env:
          GITHUB_TOKEN: ${{ secrets.GITOPS_PAT }}
        run: |
          # mindflow-gitops apps/frontend-web/overlays/dev/kustomization.yaml 업데이트
          # ...
```

## 5. Required Secrets (각 repo에 등록)

| Secret | 용도 |
|--------|------|
| `AWS_ACCOUNT_ID` | OIDC role ARN 구성 |
| `GITOPS_PAT` | mindflow-gitops repo write 권한 |
| `MIRROR_PAT` | mindflow-mirror repo force push 권한 |
| `SCHEMA_REGISTRY_URL` | Schema Registry 엔드포인트 |
| `SCHEMA_REGISTRY_API_KEY` / `_SECRET` | Schema Registry 인증 |

## 6. GitHub Environments (Production 보호)

mindflow-gitops repo에 `production` Environment 생성:
- **Required reviewers**: 팀장 + 1명
- **Wait timer**: 5분 (변경 후 자동 배포 전 대기)
- **Branch restriction**: main only

prod overlay PR이 main에 머지되면 Environment approval 트리거.

## 7. CI 성공 조건 (PR 머지 차단)

| 체크 | 차단 |
|------|------|
| `test` job 통과 | ✅ 필수 |
| `verifyModule` (Spring Modulith 의존성) | ✅ 필수 |
| JaCoCo coverage ≥ 80% | ✅ 필수 (soft gate 2주, 이후 hard gate) |
| Trivy security scan | ⚠ Critical 발견 시 차단 |
| 1명 이상 Approve | ✅ 필수 |
| 코드 리뷰 SLA 2시간 | ⚠ 알림만 (차단 X) |

## 8. 첫 PR 검증 시나리오 (Week 1 Day 1)

각 owner가 자기 repo에 첫 PR (README 수정 정도) 올려서 다음 검증:
1. CI 통과 (test + build-and-push + update-gitops + mirror-sync)
2. ArgoCD가 dev 환경에 새 image tag 감지 + sync
3. EKS dev namespace에 Pod Running 확인
4. `/actuator/health` 200 응답
5. mindflow-mirror에 해당 service 디렉토리 자동 생성됨
6. Slack #deploys 채널에 ArgoCD 알림 도착
