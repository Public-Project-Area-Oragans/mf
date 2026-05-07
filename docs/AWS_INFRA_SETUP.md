# AWS Infra Setup — Week 0 인프라 사전 트랙

> **담당**: SRE 풀가동 (5일), 팀장 보조 (Day 4-5)
>
> **목표**: Week 1 시작 시점에 EKS 클러스터 + ArgoCD + 데이터 인프라 (RDS/MSK/ElastiCache) 모두 동작 가능 상태.

## 1. AWS 리소스 인벤토리 (3 환경: dev/staging/prod)

| 리소스 | dev | staging | prod |
|--------|-----|---------|------|
| EKS 클러스터 | 1.30, 2 node (t3.medium) | 1.30, 3 node (t3.large) | 1.30, Karpenter Auto-scale (m5.xlarge baseline) |
| RDS PostgreSQL | db.t3.medium, Single-AZ | db.t3.large, Multi-AZ | db.r5.xlarge, Multi-AZ + Read Replica |
| MSK Kafka | 2 broker (kafka.t3.small) | 3 broker (kafka.m5.large) Multi-AZ | 3 broker (kafka.m5.large) Multi-AZ + 2 더 |
| ElastiCache Redis | 1 node (cache.t3.micro) | 2 node cluster | 3 node cluster |
| S3 버킷 | mindflow-attachments-dev | mindflow-attachments-staging | mindflow-attachments-prod |
| ECR | 8개 repo (서비스마다) | 동일 (공유) | 동일 (공유) |

## 2. Terraform 디렉토리 구조 (권장)

```
infra-terraform/   (별도 repo 또는 mindflow-gitops/terraform/)
├── modules/
│   ├── eks/
│   ├── rds/
│   ├── msk/
│   ├── elasticache/
│   ├── ecr/
│   ├── s3/
│   ├── vpc/
│   └── iam/
├── environments/
│   ├── dev/
│   │   └── main.tf
│   ├── staging/
│   │   └── main.tf
│   └── prod/
│       └── main.tf
└── README.md
```

## 3. 핵심 Terraform 모듈

### vpc

```hcl
module "vpc" {
  source = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"

  name = "mindflow-${var.env}"
  cidr = "10.0.0.0/16"

  azs = ["ap-northeast-2a", "ap-northeast-2c"]
  private_subnets = ["10.0.1.0/24", "10.0.2.0/24"]
  public_subnets  = ["10.0.101.0/24", "10.0.102.0/24"]

  enable_nat_gateway = true
  single_nat_gateway = var.env != "prod"   # prod만 Multi-AZ NAT
  enable_dns_hostnames = true

  # EKS Tags
  public_subnet_tags = {
    "kubernetes.io/role/elb" = "1"
  }
  private_subnet_tags = {
    "kubernetes.io/role/internal-elb" = "1"
    "karpenter.sh/discovery" = "mindflow-${var.env}"
  }
}
```

### eks

```hcl
module "eks" {
  source = "terraform-aws-modules/eks/aws"
  version = "~> 20.0"

  cluster_name = "mindflow-${var.env}"
  cluster_version = "1.30"

  vpc_id = module.vpc.vpc_id
  subnet_ids = module.vpc.private_subnets

  cluster_endpoint_public_access = true
  cluster_endpoint_public_access_cidrs = ["0.0.0.0/0"]   # IP 화이트리스트 권장

  cluster_addons = {
    coredns = { most_recent = true }
    kube-proxy = { most_recent = true }
    vpc-cni = { most_recent = true }
    aws-ebs-csi-driver = { most_recent = true }
  }

  eks_managed_node_groups = {
    general = {
      min_size = 2
      max_size = var.env == "prod" ? 10 : 5
      desired_size = var.env == "prod" ? 3 : 2
      instance_types = [var.env == "prod" ? "m5.xlarge" : "t3.large"]
    }
  }

  # IRSA enable
  enable_irsa = true
}
```

### rds

```hcl
module "rds" {
  source = "terraform-aws-modules/rds/aws"
  version = "~> 6.0"

  identifier = "mindflow-${var.env}"
  engine = "postgres"
  engine_version = "16"
  instance_class = var.env == "prod" ? "db.r5.xlarge" : "db.t3.medium"

  allocated_storage = var.env == "prod" ? 100 : 20
  storage_encrypted = true

  db_name  = "mindflow"
  username = "mindflow"
  manage_master_user_password = true   # Secrets Manager 자동 관리

  multi_az = var.env != "dev"
  vpc_security_group_ids = [module.eks.cluster_primary_security_group_id]
  subnet_ids = module.vpc.database_subnets

  parameter_group_name = aws_db_parameter_group.pgvector.name
  performance_insights_enabled = true
  backup_retention_period = var.env == "prod" ? 7 : 1
}

resource "aws_db_parameter_group" "pgvector" {
  name = "mindflow-${var.env}-pgvector"
  family = "postgres16"

  parameter {
    name = "shared_preload_libraries"
    value = "pgvector"
    apply_method = "pending-reboot"
  }
}
```

### msk

```hcl
resource "aws_msk_cluster" "mindflow" {
  cluster_name = "mindflow-${var.env}"
  kafka_version = "3.7.0"
  number_of_broker_nodes = var.env == "dev" ? 2 : 3

  broker_node_group_info {
    instance_type = var.env == "prod" ? "kafka.m5.large" : "kafka.t3.small"
    client_subnets = module.vpc.private_subnets
    security_groups = [aws_security_group.msk.id]

    storage_info {
      ebs_storage_info {
        volume_size = 100
      }
    }
  }

  client_authentication {
    sasl {
      iam = true
    }
  }

  encryption_info {
    encryption_in_transit {
      client_broker = "TLS"
      in_cluster = true
    }
  }
}
```

> **MSK 대안**: Confluent Cloud (관리 부담 ↓, 비용 ↑). Schema Registry 포함 패키지가 있어 추천.

### elasticache

```hcl
resource "aws_elasticache_replication_group" "redis" {
  replication_group_id = "mindflow-${var.env}"
  description = "MindFlow Redis"
  engine = "redis"
  engine_version = "7.1"
  node_type = var.env == "prod" ? "cache.r6g.large" : "cache.t3.micro"

  num_cache_clusters = var.env == "dev" ? 1 : 2
  automatic_failover_enabled = var.env != "dev"
  multi_az_enabled = var.env == "prod"

  subnet_group_name = aws_elasticache_subnet_group.redis.name
  security_group_ids = [aws_security_group.redis.id]

  at_rest_encryption_enabled = true
  transit_encryption_enabled = true
  auth_token = random_password.redis.result   # Secrets Manager에 저장
}
```

### ecr

```hcl
resource "aws_ecr_repository" "services" {
  for_each = toset([
    "mindflow-core",
    "mindflow-identity",
    "mindflow-notification",
    "mindflow-bff",
    "mindflow-frontend-web"
  ])

  name = each.value
  image_tag_mutability = "IMMUTABLE"

  image_scanning_configuration {
    scan_on_push = true
  }

  encryption_configuration {
    encryption_type = "AES256"
  }
}

resource "aws_ecr_lifecycle_policy" "policy" {
  for_each = aws_ecr_repository.services

  repository = each.value.name
  policy = jsonencode({
    rules = [
      {
        rulePriority = 1
        description = "Keep last 30 images"
        selection = {
          tagStatus = "any"
          countType = "imageCountMoreThan"
          countNumber = 30
        }
        action = { type = "expire" }
      }
    ]
  })
}
```

### iam (GitHub OIDC for ECR push)

```hcl
data "aws_iam_policy_document" "github_actions_assume" {
  statement {
    actions = ["sts:AssumeRoleWithWebIdentity"]
    principals {
      type = "Federated"
      identifiers = [aws_iam_openid_connect_provider.github.arn]
    }
    condition {
      test = "StringEquals"
      variable = "token.actions.githubusercontent.com:aud"
      values = ["sts.amazonaws.com"]
    }
    condition {
      test = "StringLike"
      variable = "token.actions.githubusercontent.com:sub"
      values = ["repo:Public-Project-Area-Oragans/mindflow-*:*"]
    }
  }
}

resource "aws_iam_role" "github_actions_ecr_push" {
  name = "github-actions-ecr-push"
  assume_role_policy = data.aws_iam_policy_document.github_actions_assume.json
}

resource "aws_iam_role_policy_attachment" "ecr_full" {
  role = aws_iam_role.github_actions_ecr_push.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryPowerUser"
}
```

## 4. ArgoCD 설치 (helm)

```bash
# kubectl context를 EKS로 전환
aws eks update-kubeconfig --region ap-northeast-2 --name mindflow-dev

# ArgoCD namespace
kubectl create namespace argocd

# ArgoCD helm install
helm repo add argo https://argoproj.github.io/argo-helm
helm install argocd argo/argo-cd \
  --namespace argocd \
  --set server.ingress.enabled=true \
  --set server.ingress.ingressClassName=alb \
  --set server.ingress.hosts[0]=argocd.mindflow.app

# 초기 admin 비밀번호 확인
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d
```

## 5. AWS Load Balancer Controller 설치

```bash
helm repo add eks https://aws.github.io/eks-charts
helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=mindflow-dev \
  --set serviceAccount.create=true \
  --set serviceAccount.annotations."eks\.amazonaws\.com/role-arn"=arn:aws:iam::ACCOUNT:role/AWSLoadBalancerControllerRole
```

## 6. External Secrets Operator 설치

```bash
helm repo add external-secrets https://charts.external-secrets.io
helm install external-secrets external-secrets/external-secrets \
  -n external-secrets \
  --create-namespace
```

ClusterSecretStore (AWS Secrets Manager 연동):

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ClusterSecretStore
metadata:
  name: aws-secretsmanager
spec:
  provider:
    aws:
      service: SecretsManager
      region: ap-northeast-2
      auth:
        jwt:
          serviceAccountRef:
            name: external-secrets
            namespace: external-secrets
```

## 7. cert-manager 설치

```bash
helm repo add jetstack https://charts.jetstack.io
helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --create-namespace \
  --set installCRDs=true
```

## 8. Observability 스택

### Prometheus + Grafana (kube-prometheus-stack)

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install kube-prometheus prometheus-community/kube-prometheus-stack \
  -n observability \
  --create-namespace \
  --set grafana.adminPassword=changeme
```

### Tempo + Loki

```bash
helm install tempo grafana/tempo -n observability
helm install loki grafana/loki -n observability
```

### OTel Collector

```bash
helm install otel-collector open-telemetry/opentelemetry-collector \
  -n observability \
  --values otel-collector-values.yaml
```

> 또는 **Datadog/Grafana Cloud** 관리형 추천 (운영 부담 ↓).

## 9. Week 0 종료 검증

- [ ] `kubectl get nodes` → EKS Worker 정상
- [ ] `kubectl get pods -n argocd` → ArgoCD 실행 중
- [ ] ArgoCD UI 접근 가능 (`https://argocd.mindflow.app`)
- [ ] `aws rds describe-db-instances --db-instance-identifier mindflow-dev` → available
- [ ] MSK 클러스터 active
- [ ] ElastiCache Redis available
- [ ] ECR 8개 repo 생성됨
- [ ] AWS Secrets Manager에 JWT keypair, RDS password 등록됨
- [ ] Domain 연결: `https://api-dev.mindflow.app` ALB로 라우팅 (테스트 endpoint)
