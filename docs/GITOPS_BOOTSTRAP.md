# GitOps Bootstrap — mindflow-gitops (ArgoCD + Kustomize)

## 1. 디렉토리 구조

```
mindflow-gitops/
├── apps/
│   ├── core/
│   │   ├── base/
│   │   │   ├── deployment.yaml
│   │   │   ├── service.yaml          (+ HPA)
│   │   │   ├── configmap.yaml
│   │   │   ├── externalsecret.yaml   — AWS Secrets Manager 연동
│   │   │   └── kustomization.yaml
│   │   └── overlays/
│   │       ├── dev/kustomization.yaml
│   │       ├── staging/kustomization.yaml
│   │       └── prod/kustomization.yaml
│   ├── identity/                     — 동일 구조
│   ├── notification/
│   ├── bff/
│   └── frontend-web/
├── infra/                            — 클러스터 인프라
│   ├── ingress/                      — AWS Load Balancer Controller
│   ├── cert-manager/
│   ├── external-secrets/
│   ├── monitoring/
│   ├── kafka-msk/                    — MSK 연결 설정
│   └── redis-elasticache/
├── argocd/
│   ├── applicationset.yaml
│   ├── projects/mindflow-project.yaml
│   └── notifications.yaml
└── README.md
```

## 2. ArgoCD ApplicationSet

```yaml
# argocd/applicationset.yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: mindflow-services
  namespace: argocd
spec:
  generators:
    - matrix:
        generators:
          - list:
              elements:
                - service: core
                - service: identity
                - service: notification
                - service: bff
                - service: frontend-web
          - list:
              elements:
                - env: dev
                  cluster: in-cluster
                  targetRevision: main
                - env: staging
                  cluster: in-cluster
                  targetRevision: main
                - env: prod
                  cluster: in-cluster
                  targetRevision: main
  template:
    metadata:
      name: 'mindflow-{{service}}-{{env}}'
      labels:
        service: '{{service}}'
        env: '{{env}}'
    spec:
      project: mindflow
      source:
        repoURL: 'https://github.com/Public-Project-Area-Oragans/mindflow-gitops'
        targetRevision: '{{targetRevision}}'
        path: 'apps/{{service}}/overlays/{{env}}'
      destination:
        server: '{{cluster}}'
        namespace: 'mindflow-{{env}}'
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
        syncOptions:
          - CreateNamespace=true
          - ServerSideApply=true
        retry:
          limit: 5
          backoff:
            duration: 5s
            factor: 2
            maxDuration: 3m
```

## 3. apps/core/base/deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mindflow-core
spec:
  replicas: 2
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 25%
      maxSurge: 25%
  selector:
    matchLabels:
      app: mindflow-core
  template:
    metadata:
      labels:
        app: mindflow-core
    spec:
      serviceAccountName: mindflow-core   # IRSA
      containers:
        - name: mindflow-core
          image: PLACEHOLDER:latest        # overlay에서 주입
          ports:
            - name: http
              containerPort: 8080
            - name: ws
              containerPort: 8081
          envFrom:
            - configMapRef:
                name: mindflow-core-config
            - secretRef:
                name: mindflow-core-secrets
          resources:
            requests: { cpu: 500m, memory: 1Gi }
            limits: { cpu: 2000m, memory: 2Gi }
          startupProbe:
            httpGet: { path: /actuator/health, port: http }
            initialDelaySeconds: 30
            periodSeconds: 10
            failureThreshold: 30
          livenessProbe:
            httpGet: { path: /actuator/health/liveness, port: http }
            periodSeconds: 30
          readinessProbe:
            httpGet: { path: /actuator/health/readiness, port: http }
            periodSeconds: 10
          lifecycle:
            preStop:
              exec:
                command: ["sh", "-c", "sleep 15"]
```

## 4. apps/core/base/service.yaml + HPA

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mindflow-core
spec:
  type: ClusterIP
  ports:
    - { name: http, port: 80, targetPort: http }
    - { name: ws, port: 8081, targetPort: ws }
  selector:
    app: mindflow-core
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: mindflow-core
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: mindflow-core
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource: { name: cpu, target: { type: Utilization, averageUtilization: 70 } }
    - type: Resource
      resource: { name: memory, target: { type: Utilization, averageUtilization: 80 } }
```

## 5. apps/core/base/externalsecret.yaml

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: mindflow-core-secrets
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secretsmanager
    kind: ClusterSecretStore
  target:
    name: mindflow-core-secrets
  data:
    - secretKey: DB_PASSWORD
      remoteRef:
        key: mindflow/{{env}}/rds/password   # AWS Secrets Manager 키
    - secretKey: JWT_PUBLIC_KEY
      remoteRef:
        key: mindflow/jwt/public-key
    - secretKey: OPENAI_API_KEY
      remoteRef:
        key: mindflow/openai/api-key
    - secretKey: SCHEMA_REGISTRY_API_KEY
      remoteRef:
        key: mindflow/schema-registry/api-key
    - secretKey: SCHEMA_REGISTRY_API_SECRET
      remoteRef:
        key: mindflow/schema-registry/api-secret
```

## 6. apps/core/base/configmap.yaml

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: mindflow-core-config
data:
  SPRING_PROFILES_ACTIVE: "PLACEHOLDER"     # overlay에서 dev/staging/prod
  AWS_REGION: "ap-northeast-2"
  KAFKA_BROKERS: "PLACEHOLDER"               # overlay에서 MSK 엔드포인트
  SCHEMA_REGISTRY_URL: "PLACEHOLDER"
  DB_HOST: "PLACEHOLDER"
  REDIS_HOST: "PLACEHOLDER"
  S3_BUCKET_ATTACHMENTS: "PLACEHOLDER"
  OTEL_EXPORTER_OTLP_ENDPOINT: "http://otel-collector.observability.svc.cluster.local:4317"
  OTEL_TRACES_SAMPLER_ARG: "PLACEHOLDER"     # dev: 1.0, staging: 0.5, prod: 0.1
  RAG_LLM_PROVIDER: "openai"
  RAG_LLM_MODEL: "gpt-4o-mini"
  RAG_TOP_N: "5"
  COLLAB_LOCK_TTL_SECONDS: "5"
```

## 7. apps/core/base/kustomization.yaml

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - deployment.yaml
  - service.yaml
  - configmap.yaml
  - externalsecret.yaml

commonLabels:
  app.kubernetes.io/name: mindflow-core
  app.kubernetes.io/part-of: mindflow

images:
  - name: PLACEHOLDER
    newName: ACCOUNT.dkr.ecr.ap-northeast-2.amazonaws.com/mindflow-core
    newTag: latest
```

## 8. apps/core/overlays/dev/kustomization.yaml

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: mindflow-dev

resources:
  - ../../base

images:
  - name: PLACEHOLDER
    newName: ACCOUNT.dkr.ecr.ap-northeast-2.amazonaws.com/mindflow-core
    newTag: abc1234   # CI에서 자동 업데이트

configMapGenerator:
  - name: mindflow-core-config
    behavior: merge
    literals:
      - SPRING_PROFILES_ACTIVE=dev
      - KAFKA_BROKERS=b-1.msk-dev.xxx.amazonaws.com:9098
      - SCHEMA_REGISTRY_URL=https://schema-registry-dev.mindflow.app
      - DB_HOST=mindflow-dev.xxx.rds.amazonaws.com
      - REDIS_HOST=mindflow-dev.xxx.ng.0001.apn2.cache.amazonaws.com
      - S3_BUCKET_ATTACHMENTS=mindflow-attachments-dev
      - OTEL_TRACES_SAMPLER_ARG=1.0

patches:
  - target:
      kind: Deployment
      name: mindflow-core
    patch: |-
      - op: replace
        path: /spec/replicas
        value: 1
      - op: replace
        path: /spec/template/spec/containers/0/resources/limits/memory
        value: 1Gi
```

## 9. apps/core/overlays/prod/kustomization.yaml

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: mindflow-prod

resources:
  - ../../base

images:
  - name: PLACEHOLDER
    newName: ACCOUNT.dkr.ecr.ap-northeast-2.amazonaws.com/mindflow-core
    newTag: stable-v1.0.0   # manual approval 후 변경

configMapGenerator:
  - name: mindflow-core-config
    behavior: merge
    literals:
      - SPRING_PROFILES_ACTIVE=prod
      - KAFKA_BROKERS=b-1.msk-prod.xxx.amazonaws.com:9098
      - SCHEMA_REGISTRY_URL=https://schema-registry.mindflow.app
      - DB_HOST=mindflow-prod.xxx.rds.amazonaws.com
      - REDIS_HOST=mindflow-prod.xxx.ng.0001.apn2.cache.amazonaws.com
      - S3_BUCKET_ATTACHMENTS=mindflow-attachments-prod
      - OTEL_TRACES_SAMPLER_ARG=0.1

patches:
  - target:
      kind: Deployment
      name: mindflow-core
    patch: |-
      - op: replace
        path: /spec/replicas
        value: 3
      - op: replace
        path: /spec/template/spec/containers/0/resources/limits/cpu
        value: 4000m
      - op: replace
        path: /spec/template/spec/containers/0/resources/limits/memory
        value: 4Gi
  - target:
      kind: HorizontalPodAutoscaler
      name: mindflow-core
    patch: |-
      - op: replace
        path: /spec/maxReplicas
        value: 20
```

## 10. argocd/projects/mindflow-project.yaml

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: mindflow
  namespace: argocd
spec:
  description: MindFlow PKM Project
  sourceRepos:
    - 'https://github.com/Public-Project-Area-Oragans/mindflow-gitops'
  destinations:
    - namespace: 'mindflow-*'
      server: 'https://kubernetes.default.svc'
  clusterResourceWhitelist:
    - group: ''
      kind: Namespace
  namespaceResourceBlacklist:
    - group: ''
      kind: ResourceQuota
  roles:
    - name: developer
      policies:
        - p, proj:mindflow:developer, applications, get, mindflow/*, allow
        - p, proj:mindflow:developer, applications, sync, mindflow/*-dev, allow
      groups:
        - mindflow:developer
    - name: sre
      policies:
        - p, proj:mindflow:sre, applications, *, mindflow/*, allow
      groups:
        - mindflow:sre
```

## 11. argocd/notifications.yaml

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-notifications-cm
  namespace: argocd
data:
  service.slack: |
    token: $slack-token
  template.app-deployed: |
    message: |
      ✅ {{.app.metadata.name}} deployed to {{.app.spec.destination.namespace}}
      Revision: {{.app.status.sync.revision}}
  template.app-sync-failed: |
    message: |
      ❌ Sync failed: {{.app.metadata.name}}
      Reason: {{.app.status.operationState.message}}
  trigger.on-deployed: |
    - when: app.status.operationState.phase in ['Succeeded'] and app.status.health.status == 'Healthy'
      send: [app-deployed]
  trigger.on-sync-failed: |
    - when: app.status.operationState.phase in ['Error', 'Failed']
      send: [app-sync-failed]
  subscriptions: |
    - recipients:
        - slack:deploys
      triggers:
        - on-deployed
        - on-sync-failed
```

## 12. infra/ingress/ingress.yaml

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: mindflow-bff
  namespace: mindflow-prod
  annotations:
    kubernetes.io/ingress.class: alb
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTPS": 443}]'
    alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:ap-northeast-2:ACCOUNT:certificate/xxx
    alb.ingress.kubernetes.io/healthcheck-path: /actuator/health
spec:
  rules:
    - host: api.mindflow.app
      http:
        paths:
          - path: /api/v1
            pathType: Prefix
            backend:
              service:
                name: mindflow-bff
                port:
                  number: 80
    - host: app.mindflow.app
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: mindflow-frontend-web
                port:
                  number: 80
```
