# AWS FinOps Cost Analytics Platform — `save-cash`
**Blueprint ID:** `tpl_436f55663983`
**Region:** US-EAST-1 (North Virginia)
**Environment:** Development
**Tier:** PREMIUM
**Author:** CloudGods.io
**Estimated Monthly Cost:** $250.00 USD

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Architecture Overview](#architecture-overview)
3. [Architecture Diagram](#architecture-diagram)
4. [Service Breakdown](#service-breakdown)
5. [Data Flow](#data-flow)
6. [Security Design](#security-design)
7. [Scalability & Availability](#scalability--availability)
8. [Cost Breakdown](#cost-breakdown)
9. [Disaster Recovery](#disaster-recovery)
10. [Assumptions & Constraints](#assumptions--constraints)
11. [Anti-Patterns Avoided](#anti-patterns-avoided)
12. [Next Steps](#next-steps)

---

## Executive Summary

The `save-cash` FinOps Cost Analytics Platform is a cloud-native AWS infrastructure blueprint designed to ingest, process, store, and visualize AWS cost and usage data across one or more AWS accounts. It provides engineering and finance teams with real-time visibility into cloud spend, budget threshold alerting, cost anomaly detection, and historical trend analysis.

The architecture is built on a containerized application tier (ECS), a relational cost data store (RDS Aurora), an object storage layer for raw Cost and Usage Reports (S3), an async messaging backbone (SQS + EventBridge), and a comprehensive observability stack (CloudWatch). Security is enforced via WAF & Shield at the edge and Secrets Manager for credential lifecycle management.

This blueprint targets the **development environment** in `us-east-1` with a balanced cost/performance posture, 99.9% availability target, and auto-scaling compute.

---

## Architecture Overview

### Design Principles

- **Separation of concerns** — Ingestion, processing, storage, and presentation tiers are decoupled
- **Event-driven by default** — SQS and EventBridge decouple producers from consumers, enabling resilient async workflows
- **Least privilege** — All ECS tasks and services are granted only the permissions required via IAM task roles
- **Secrets rotation** — RDS credentials and API keys are stored and auto-rotated in Secrets Manager
- **Observability-first** — CloudWatch metrics, alarms, and dashboards are provisioned alongside every service

### Architectural Layers

| Layer | Services | Purpose |
|-------|----------|---------|
| Networking | VPC | Isolated private network with public/private subnet segmentation |
| Compute | ECS | Containerized application and worker tier with auto-scaling |
| Database | RDS Aurora | Relational store for cost records, budgets, and aggregations |
| Storage | S3 | Raw CUR landing zone and processed report storage |
| Security | WAF & Shield, Secrets Manager | Edge protection and credential lifecycle management |
| Messaging | SQS, EventBridge | Async ingestion queue and scheduled workflow orchestration |
| Observability | CloudWatch | Metrics, alarms, dashboards, and log aggregation |

---

## Architecture Diagram

```mermaid
graph TD
    subgraph Internet
        USER[👤 Internal Users]
        AWSCUR[AWS Cost & Usage Reports]
    end

    subgraph AWS_US_EAST_1["AWS us-east-1 (North Virginia)"]

        subgraph VPC["Amazon VPC"]

            subgraph Public_Subnets["Public Subnets (AZ-a, AZ-b)"]
                ALB[Application Load Balancer]
                WAF[WAF & Shield]
                NAT[NAT Gateways x2]
            end

            subgraph Private_Subnets["Private Subnets (AZ-a, AZ-b)"]

                subgraph ECS_Cluster["ECS Cluster (Fargate)"]
                    API[API Service\nFinOps Dashboard Backend]
                    WORKER[Ingestion Worker\nCUR Processor]
                end

                subgraph Data_Tier["Data Tier"]
                    AURORA[(RDS Aurora\nCost Records DB)]
                    CACHE[ElastiCache\nOptional Query Cache]
                end

            end

        end

        subgraph Messaging["Messaging & Orchestration"]
            SQS_Q[SQS Queue\nCUR Ingestion Jobs]
            DLQ[SQS Dead Letter Queue]
            EB[EventBridge\nScheduler + Rules]
        end

        subgraph Storage["Object Storage"]
            S3_CUR[S3 Bucket\nRaw CUR Landing Zone]
            S3_REPORTS[S3 Bucket\nProcessed Reports & Exports]
        end

        subgraph Security["Security"]
            SM[Secrets Manager\nDB Creds + API Keys]
            IAM[IAM Task Roles]
        end

        subgraph Observability["Observability"]
            CW[CloudWatch\nMetrics + Logs + Alarms]
            CW_DASH[CloudWatch Dashboard\nsave-cash-dev]
        end

    end

    USER -->|HTTPS| WAF
    WAF --> ALB
    ALB --> API
    AWSCUR -->|Delivery| S3_CUR
    S3_CUR -->|S3 Event Notification| SQS_Q
    EB -->|Scheduled Trigger| SQS_Q
    SQS_Q --> WORKER
    SQS_Q -->|Failure| DLQ
    WORKER --> AURORA
    WORKER --> S3_REPORTS
    API --> AURORA
    API --> S3_REPORTS
    ECS_Cluster --> SM
    ECS_Cluster --> CW
    AURORA --> CW
    SQS_Q --> CW
    CW --> CW_DASH
    NAT --> Internet
```

---

## Service Breakdown

### 1. Amazon VPC (`vpc`)

**Role:** Network foundation providing isolation, segmentation, and controlled ingress/egress.

**Configuration:**
- 1 VPC across 2 Availability Zones (`us-east-1a`, `us-east-1b`)
- 2 Public subnets — hosts Application Load Balancer and NAT Gateways
- 2 Private subnets — hosts ECS tasks and RDS Aurora
- 2 NAT Gateways (one per AZ) for outbound internet access from private subnets
- Internet Gateway for inbound public traffic
- Route tables: 1 public, 2 private (per AZ)
- VPC Flow Logs enabled → CloudWatch Logs

**Why VPC:** All compute and data resources must be isolated from the public internet. Private subnets prevent direct inbound access to ECS tasks and RDS. NAT Gateways enable ECS workers to reach external AWS APIs (e.g., Cost Explorer, Pricing API) without exposing them publicly.

---

### 2. Amazon ECS (`ecs`)

**Role:** Containerized compute tier running the FinOps dashboard backend and CUR ingestion workers.

**Configuration:**
- ECS Cluster using **Fargate** (serverless compute — no EC2 instance management)
- **API Service:** Serves the FinOps dashboard REST API; connected to ALB via target group
  - Min tasks: 1, Max tasks: 10
  - Auto-scaling on CPU (target 60%) and Memory (target 70%)
- **Ingestion Worker Service:** Polls SQS queue for CUR processing jobs
  - Min tasks: 1, Max tasks: 5
  - Auto-scaling on SQS queue depth (target: 10 messages/task)
- Task roles grant least-privilege access to S3, SQS, Secrets Manager, and RDS
- CloudWatch Container Insights enabled

**Why ECS over EKS:** The `save-cash` platform has two well-defined services with clear scaling patterns. ECS Fargate provides the right balance of simplicity and flexibility without the operational overhead of managing a Kubernetes control plane. EKS would be appropriate if the team already operates Kubernetes at scale or requires advanced scheduling.

---

### 3. Amazon RDS Aurora (`rds_aurora`)

**Role:** Relational database storing cost records, resource inventory, budget configurations, team allocations, and aggregated analytics.

**Configuration:**
- Aurora MySQL-compatible (or PostgreSQL-compatible) cluster
- 1 Writer instance + 1 Reader instance (Multi-AZ by default in Aurora)
- Instance type: `db.t4g.medium` (balanced cost/performance for dev)
- Aurora Serverless v2 scaling: 0.5 – 8 ACUs (auto-scales with query load)
- Automated backups: 7-day retention
- Encryption at rest: AWS-managed KMS key
- Credentials stored in Secrets Manager with automatic rotation (30-day cycle)
- Performance Insights enabled

**Schema Overview (logical):**
- `cost_records` — Daily/hourly cost entries per service, account, and tag
- `budgets` — Budget thresholds per team, project, or cost center
- `anomalies` — Detected cost anomalies with severity scores
- `resource_inventory` — Tagged resource catalog with owner metadata
- `allocations` — Showback/chargeback allocation rules

**Why Aurora over RDS:** Aurora provides up to 5x MySQL performance, automatic storage scaling, and instant failover — all at a comparable price point to standard RDS Multi-AZ. The Aurora Serverless v2 option avoids paying for idle capacity during off-peak hours, which is valuable for a dev environment.

---

### 4. Amazon S3 (`s3`)

**Role:** Object storage for raw AWS Cost and Usage Reports (CUR) and processed cost export files.

**Buckets:**
- `save-cash-cur-landing-dev` — Raw CUR delivery target configured in AWS Billing console
  - Lifecycle policy: Transition to S3 Intelligent-Tiering after 30 days
  - Versioning: Enabled
  - Server-side encryption: SSE-S3
  - Event notifications → SQS queue on `s3:ObjectCreated:*`
- `save-cash-reports-dev` — Processed cost reports, dashboard exports, and scheduled report outputs
  - Lifecycle policy: Expire after 180 days
  - Server-side encryption: SSE-S3

**Why S3:** AWS CUR files are delivered natively to S3. S3's virtually unlimited capacity, durability (11 9s), and low cost make it the natural choice for a data landing zone. S3 event notifications provide zero-latency triggers to SQS when new CUR files arrive.

---

### 5. AWS Secrets Manager (`secretsmanager`)

**Role:** Centralized secret storage and automatic rotation for all credentials used by the platform.

**Secrets managed:**
- `save-cash/dev/rds/master-credentials` — RDS Aurora master username and password (auto-rotated every 30 days)
- `save-cash/dev/cost-explorer/api-key` — AWS Cost Explorer API credentials
- `save-cash/dev/app/jwt-secret` — JWT signing secret for the dashboard API

**Why Secrets Manager over SSM Parameter Store:** Secrets Manager provides native automatic rotation for RDS credentials via Lambda rotation functions — a critical capability for a platform handling internal billing data. Parameter Store is appropriate for non-secret configuration values but lacks native secret rotation.

---

### 6. AWS WAF & Shield (`wafandshield`)

**Role:** Edge protection for the Application Load Balancer and FinOps dashboard API.

**Configuration:**
- WAF Web ACL attached to the Application Load Balancer
- Managed rule groups enabled:
  - `AWSManagedRulesCommonRuleSet` — OWASP Top 10 protection
  - `AWSManagedRulesKnownBadInputsRuleSet` — Log4j, path traversal, etc.
- Rate limiting rule: 2,000 requests per 5 minutes per IP
- AWS Shield Standard (included, no additional cost)
- WAF logs → CloudWatch Logs

**Why WAF even for an internal tool:** The FinOps dashboard is exposed via HTTPS through an ALB. Even internal tools can be targets for lateral movement attacks from within the network. WAF provides a lightweight, managed protection layer at minimal cost.

---

### 7. Amazon CloudWatch (`cloudwatch`)

**Role:** Primary observability platform for all services in the `save-cash` architecture.

**Configuration:**
- **Dashboards:** `save-cash-dev` — single-pane view of ECS task health, RDS CPU/connections, SQS queue depth, and S3 request metrics
- **Alarms:**
  - ECS CPU > 80% for 5 minutes → SNS notification
  - RDS FreeStorageSpace < 10GB → SNS notification
  - SQS ApproximateNumberOfMessagesNotVisible > 50 → SNS notification (worker scaling trigger)
  - SQS ApproximateAgeOfOldestMessage > 3600 seconds → SNS notification (DLQ investigation)
- **Log Groups:**
  - `/ecs/save-cash-api-dev`
  - `/ecs/save-cash-worker-dev`
  - `/rds/save-cash-aurora-dev`
  - `/vpc/save-cash-flowlogs-dev`
  - `/waf/save-cash-dev`
- **Container Insights:** Enabled on ECS cluster for task-level CPU, memory, and network metrics

**Why CloudWatch over Grafana/Prometheus:** For a single-region, moderate-scale dev deployment, CloudWatch provides sufficient observability without the operational overhead of managing a Prometheus scrape infrastructure and Grafana instance. The native AWS integration means zero agent configuration for ECS, RDS, SQS, and S3 metrics.

---

### 8. Amazon SQS (`sqs`)

**Role:** Async message queue decoupling S3 CUR delivery events from ECS ingestion workers.

**Configuration:**
- **Main Queue:** `save-cash-cur-ingestion-dev`
  - Visibility timeout: 300 seconds (5 minutes — matches max CUR processing time)
  - Message retention: 4 days
  - Encryption: SSE-SQS
- **Dead Letter Queue (DLQ):** `save-cash-cur-ingestion-dlq-dev`
  - Max receive count: 3 (message moved to DLQ after 3 failed processing attempts)
  - CloudWatch alarm on DLQ depth > 0

**Why SQS:** CUR files can be large (hundreds of MB). SQS provides a durable buffer between S3 event notifications and ECS worker processing, preventing data loss if workers are temporarily unavailable or overwhelmed. The DLQ pattern ensures failed messages are captured for investigation rather than silently dropped.

---

### 9. Amazon EventBridge (`eventbridge`)

**Role:** Scheduled workflow orchestration for periodic cost data processing and alerting.

**Rules configured:**
- `save-cash-daily-cur-trigger` — Cron: `0 6 * * ? *` (6 AM UTC daily) — triggers CUR processing pipeline regardless of S3 event delivery
- `save-cash-budget-check` — Cron: `0 8 * * ? *` (8 AM UTC daily) — triggers budget threshold evaluation
- `save-cash-anomaly-detection` — Cron: `0 */4 * * ? *` (every 4 hours) — triggers cost anomaly scoring

**Why EventBridge over CloudWatch Events:** EventBridge is the modern successor to CloudWatch Events with a richer event bus model. It also supports schema discovery and integration with third-party SaaS event sources — useful for future integrations with JIRA, PagerDuty, or Slack for budget alerting.

---

## Data Flow

### Flow 1: Automated CUR Ingestion (Event-Driven)

```
AWS Billing Console
  └─→ S3 Bucket (save-cash-cur-landing-dev)
        └─→ S3 Event Notification (ObjectCreated)
              └─→ SQS Queue (save-cash-cur-ingestion-dev)
                    └─→ ECS Ingestion Worker (polls SQS)
                          ├─→ Parse & normalize CUR CSV/Parquet
                          ├─→ Write cost records → RDS Aurora
                          └─→ Write aggregated export → S3 Reports bucket
```

### Flow 2: Scheduled Processing (Time-Based)

```
EventBridge Rule (daily/periodic)
  └─→ SQS Queue (save-cash-cur-ingestion-dev)
        └─→ ECS Ingestion Worker
              ├─→ Budget threshold evaluation → RDS Aurora
              ├─→ Anomaly detection scoring → RDS Aurora
              └─→ Processed report → S3 Reports bucket
```

### Flow 3: Dashboard API (Synchronous)

```
Internal User (browser)
  └─→ HTTPS → WAF (Web ACL)
        └─→ Application Load Balancer
              └─→ ECS API Service (Fargate)
                    ├─→ JWT validation (Secrets Manager)
                    ├─→ Cost query → RDS Aurora (Reader endpoint)
                    └─→ Report download → S3 Reports bucket (pre-signed URL)
```

---

## Security Design

### Network Security
- All ECS tasks run in **private subnets** with no direct inbound internet access
- Inbound traffic enters only via the ALB in public subnets
- WAF Web ACL on ALB enforces OWASP rules and rate limiting
- VPC Flow Logs capture all network traffic for audit purposes
- Security groups follow least-privilege: ECS tasks only accept traffic from ALB security group; RDS only accepts traffic from ECS security group

### Identity & Access Management
- ECS task roles are granted only the minimum permissions required:
  - API task role: `s3:GetObject` (reports bucket), `rds-db:connect`, `secretsmanager:GetSecretValue`
  - Worker task role: `s3:GetObject` (CUR bucket), `s3:PutObject` (reports bucket), `sqs:ReceiveMessage`, `sqs:DeleteMessage`, `rds-db:connect`, `secretsmanager:GetSecretValue`
- No wildcard (`*`) permissions on any task role
- IAM policies managed via the `onekloud-provider-service-iam` repository

### Secrets Management
- Zero hardcoded credentials anywhere in the architecture
- All secrets stored in Secrets Manager with automatic rotation
- RDS master password rotated every 30 days via native Lambda rotation function
- Secrets accessed at runtime via IAM task role — no secrets in environment variables or container images

### Encryption
- Data at rest: RDS Aurora encrypted with AWS-managed KMS; S3 buckets use SSE-S3
- Data in transit: All traffic encrypted via TLS 1.2+ (ALB, RDS SSL, SQS HTTPS endpoints)
- SQS messages encrypted at rest with SSE-SQS

---

## Scalability & Availability

### Compute Scaling (ECS)
| Service | Min Tasks | Max Tasks | Scale Trigger |
|---------|-----------|-----------|---------------|
| API Service | 1 | 10 | CPU > 60% OR Memory > 70% |
| Ingestion Worker | 1 | 5 | SQS queue depth > 10 messages/task |

### Database Scaling (RDS Aurora Serverless v2)
- Storage: Auto-scales from 10 GB up to 128 TB
- Compute: Scales between 0.5 and 8 Aurora Capacity Units (ACUs) based on load
- Read replicas: 1 reader instance for dashboard query offloading

### Availability Design
- ECS tasks distributed across 2 AZs (Fargate manages placement)
- RDS Aurora: Writer + Reader across 2 AZs; automatic failover < 30 seconds
- ALB: Multi-AZ by default
- SQS: 99.9% SLA; messages durably stored across multiple AZs
- S3: 99.99% availability; 11 9s durability

### Known Limitations (Dev Environment)
- Single-region deployment — no cross-region redundancy
- No DR strategy (per requirements) — RDS automated backups provide point-in-time recovery up to 7 days
- NAT Gateway redundancy: 2 NAT Gateways (one per AZ) prevents AZ-level failure from blocking outbound traffic

---

## Cost Breakdown

| Service | Configuration | Estimated Monthly Cost |
|---------|---------------|----------------------|
| ECS Fargate | 2 services × ~1 vCPU avg, 2 GB RAM | ~$45 |
| RDS Aurora Serverless v2 | 0.5–2 ACUs avg + 20 GB storage | ~$60 |
| S3 | 50 GB storage + requests | ~$5 |
| NAT Gateway | 2 × ~10 GB/month data processed | ~$40 |
| ALB | 1 ALB + LCUs | ~$20 |
| SQS | ~1M requests/month | ~$1 |
| EventBridge | ~1M events/month | ~$1 |
| CloudWatch | Metrics + logs + dashboards | ~$20 |
| Secrets Manager | 3 secrets × $0.40 | ~$2 |
| WAF | 1 Web ACL + managed rules | ~$15 |
| **Total** | | **~$209–$250/month** |

> **Note:** Cost estimates are based on development workload levels. Production workloads with higher query volumes, more CUR data, and additional ECS tasks will increase costs proportionally. Use AWS Cost Explorer and the `save-cash` platform itself to monitor and optimize spend.

---

## Disaster Recovery

**DR Strategy:** None (per requirements) — Single region deployment.

**Data Protection:**
- RDS Aurora automated backups: 7-day point-in-time recovery
- S3 versioning enabled on the CUR landing bucket — previous CUR file versions retained
- SQS message retention: 4 days — unprocessed messages survive temporary worker outages

**Recovery Objectives (Best Effort):**
- RTO: ~30 minutes (ECS task restart + RDS failover)
- RPO: Up to 5 minutes (Aurora continuous backup)

**Upgrade Path:** If DR requirements change, this blueprint can be extended with:
- `add_blueprint_environment` to add a warm-standby in `us-west-2`
- RDS Aurora Global Database for cross-region replication
- S3 Cross-Region Replication for the CUR landing bucket

---

## Assumptions & Constraints

| # | Assumption / Constraint |
|---|------------------------|
| 1 | AWS Cost and Usage Reports (CUR) are already configured in the AWS Billing console to deliver to the S3 landing bucket |
| 2 | The FinOps dashboard frontend is a single-page application (React/Vue) served from S3 or embedded in the ECS API service |
| 3 | Authentication for the dashboard is JWT-based; an identity provider (Cognito, Okta, etc.) is out of scope for this blueprint |
| 4 | The development environment is accessed by internal users only — no public internet exposure beyond the ALB |
| 5 | A single AWS account is targeted for this deployment; multi-account CUR aggregation is handled at the AWS Organizations/CUR configuration level |
| 6 | Container images are stored in Amazon ECR (not included in this blueprint as a separate service) |
| 7 | The `us-east-1` region is chosen for lowest cost and maximum service availability |

---

## Anti-Patterns Avoided

| Anti-Pattern | How This Blueprint Avoids It |
|---|---|
| Hardcoded credentials in container images or env vars | All secrets stored in Secrets Manager; accessed at runtime via IAM task role |
| Synchronous CUR processing on API request | CUR ingestion is fully async via SQS + ECS worker; API reads from pre-processed Aurora data |
| Single NAT Gateway (AZ SPOF) | Two NAT Gateways deployed — one per AZ — preventing AZ failure from blocking all outbound traffic |
| Public subnet placement for database | RDS Aurora placed in private subnets; accessible only from ECS security group |
| Wildcard IAM permissions on ECS task roles | Separate least-privilege task roles for API and Worker services |
| Polling Aurora directly from EventBridge | EventBridge → SQS → Worker pattern decouples scheduling from execution; prevents thundering herd on RDS |
| No DLQ on SQS | Dead Letter Queue configured with CloudWatch alarm — failed CUR processing jobs are captured, not silently dropped |

---

## Next Steps

### Immediate Actions
1. **Configure AWS CUR delivery** in AWS Billing console → point to `save-cash-cur-landing-dev` S3 bucket
2. **Build container images** for the API service and ingestion worker → push to Amazon ECR
3. **Configure Secrets Manager secrets** with initial values before first ECS task deployment
4. **Set up CloudWatch alarms** notification targets (SNS → email/Slack)

### Add Environments
Extend this blueprint to staging and production when ready:
```
add_blueprint_environment(blueprint_id: "tpl_436f55663983", environment_name: "staging")
add_blueprint_environment(blueprint_id: "tpl_436f55663983", environment_name: "production")
```

### Future Enhancements
- **AWS Cognito** — Add federated identity for dashboard authentication
- **AWS Athena + Glue** — Enable ad-hoc SQL querying of raw CUR Parquet files in S3 for power users
- **AWS Bedrock** — Add AI-powered cost anomaly explanation and natural language cost queries
- **AWS CloudTrail** — Add audit logging for all API calls across the account
- **Multi-account support** — Use AWS Organizations + CUR aggregation to ingest cost data from multiple accounts into a single `save-cash` instance

---

*Generated by CloudGods.io — AWS Principal Cloud Architect Blueprint Generator*
*Blueprint ID: `tpl_436f55663983` | Generated: 2026-06-24*
