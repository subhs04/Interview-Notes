# 06 — Infrastructure as Code (Terraform, CloudFormation & GitOps)

> **Tracker ID:** `CL-06`  
> **Prerequisites:** `CL-01` (AWS Core Services), `CL-03` (Docker & Kubernetes), `CL-05` (CI/CD & 12-Factor)  
> **Pinned Stack:** Terraform 1.9 · AWS CloudFormation / AWS CDK v2 · S3 Remote State + Locking · Kubernetes 1.31 · ArgoCD (GitOps)

---

## 1. Concept / Mental Model

Provisioning VPCs, RDS PostgreSQL Multi-AZ clusters, IAM roles, and ECS/EKS clusters through the AWS Console ("ClickOps") guarantees **snowflake environments**—staging works while production fails due to a forgotten Security Group rule or parameter group tweak.

**Infrastructure as Code (IaC)** treats infrastructure definitions like application source code: versioned in Git, peer-reviewed in Pull Requests, tested in CI, and applied deterministically.

1. **Declarative vs. Imperative:**
   - **Declarative** (*Terraform, CloudFormation, Kubernetes YAML*): You declare the **desired end state** (`count = 2`, `engine_version = "16.4"`). The engine compares desired state against actual/stored state and computes the minimal diff (create, update in-place, or replace).
   - **Imperative** (*Bash + `aws cli`, Python `boto3`, procedural scripts*): You write **step-by-step commands** (`aws rds create-db-instance ...`). Re-running an imperative script fails unless you hand-code `if exists` idempotency checks everywhere.
2. **State Is the Ledger of Truth:** Terraform cannot know whether a resource was renamed, deleted, or refactored in HCL just by calling AWS APIs blindly—it relies on a **State File (`terraform.tfstate`)** mapping HCL resource blocks (`aws_db_instance.orders_db`) to real cloud IDs (`arn:aws:rds:...`).
3. **Blast Radius Control:** A single monolithic state file for VPC + RDS + 20 microservices turns every minor ECS env-var change into a lock-contention bottleneck and a catastrophic mistake risk.

> **Core Mental Model:** IaC is a **state reconciliation loop** (`Desired HCL + State File + Live Cloud API → Execution Plan`). Managing **state isolation, locking, and drift** matters far more in production than HCL syntax.

---

## 2. How It Works (Internals & Architecture)

### 2.1 Terraform Core Workflow (`init` → `plan` → `apply`)

```text
  HCL Config (*.tf) ──┐
                      ├──► [ terraform plan ] ──► Saved Plan File (tfplan)
  Remote State (S3) ──┤      1. Acquire State Lock (DynamoDB / S3 Lockfile)
  + Live AWS Refresh ─┘      2. Build Resource DAG (Dependency Graph)
                             3. Diff Desired vs. Actual (+ create, ~ update, -/+ replace)
                                       │
                                       ▼  (PR Review & Approval Gate)
                             [ terraform apply tfplan ]
                               1. Execute DAG in parallel (default concurrency = 10)
                               2. Write updated state to S3 + Release Lock
```

- **`terraform init`:** Downloads pinned provider plugins (`hashicorp/aws ~> 5.x`), initializes modules, and configures the remote backend (`s3`). Never commit `.terraform/` provider binaries to Git; **do commit `.terraform.lock.hcl`** so CI and teammates use identical provider checksums.
- **`terraform plan -out=tfplan`:** Refreshes state from AWS APIs (read-only), constructs a **Directed Acyclic Graph (DAG)** from implicit references (`aws_ecs_service.order.cluster = aws_ecs_cluster.main.id`) and explicit `depends_on`, and outputs an exact diff.
  - **`+` create**, **`~` update in-place**, **`-` destroy**, **`-/+` destroy and recreate** *(red alert for stateful resources like RDS or VPC subnets!)*.
- **`terraform apply tfplan`:** Executes the exact reviewed plan (preventing race-condition drift between review time and apply time), updates `terraform.tfstate`, and releases the lock.

---

### 2.2 Remote State, Encryption & Locking

Storing `terraform.tfstate` on a developer's laptop—or worse, committing it to Git—breaks teams and leaks secrets.

1. **Why Remote State (S3 Backend)?**
   - **Shared Source of Truth:** CI runners and engineers read/write the same state.
   - **State Locking:** Prevents two concurrent CI pipelines from running `apply` simultaneously and corrupting state or creating duplicate resources. Historically done via **S3 + DynamoDB (`dynamodb_table`)**; modern Terraform 1.9+ supports **S3-native object locking (`use_lockfile = true` in 1.10+)** alongside DynamoDB.
   - **Encryption & Versioning:** State files contain **plaintext sensitive attributes** (initial RDS passwords, TLS private keys, tokens). Always enable **S3 SSE-KMS encryption**, **bucket versioning** (recover from accidental state corruption), and **strict IAM access** (block public access).
2. **Reading Across Layers (`terraform_remote_state` vs. SSM / Data Sources):**
   - Prefer **AWS SSM Parameter Store** or **AWS `data` sources** (e.g., `data "aws_vpc" "main"`, `data "aws_subnets" "private"`) over `terraform_remote_state` so `order-service`'s pipeline doesn't need IAM read access to the entire core-network state file (which could hold sensitive outputs).

---

### 2.3 State Drift, `import`, and Safe Refactoring (`moved`)

- **State Drift:** Occurs when someone edits a Security Group or RDS parameter directly in the AWS Console ("ClickOps"), or an external tool mutates a tag.
  - **Detection:** Run a scheduled read-only CI job (`terraform plan -detailed-exitcode`) nightly. Exit code `0` = no drift, `2` = drift detected → alert Slack/PagerDuty.
  - **Remediation:** Either run `terraform apply` to revert the ClickOps change back to Git truth, or update the HCL to match intentional emergency fixes.
- **Bringing Existing Resources Under Management (`import`):**
  - Classic `terraform import aws_s3_bucket.receipts prod-payment-receipts` mutates state immediately without generating HCL.
  - **Terraform 1.5+ Declarative `import {}` block:** Peer-reviewed in Git (`plan` previews the import before modifying state, and `-generate-config-out=generated.tf` scaffolds the HCL).
- **Refactoring Without Destruction (`moved {}` block):**
  - If you rename `aws_ecs_service.order` → `aws_ecs_service.order_api` or move it into a module, Terraform thinks you deleted the old service and want to create a new one (`-/+`). Adding a `moved { from = ... to = ... }` block rewrites state pointers cleanly with **zero downtime**.

---

### 2.4 Modules & Blast Radius Isolation (Workspaces vs. Directories)

How do you isolate `dev`, `staging`, and `prod`, and separate shared **foundation infra** (VPC, RDS) from **app infra** (`order-service`, `payment-service`)?

```text
  infra/
  ├── modules/                     # Reusable, versioned blueprints (no backend block!)
  │   ├── ecs-service/             # Task def, ALB target group, IAM role, CloudWatch log group
  │   └── rds-postgres/            # Multi-AZ RDS PG 16, Subnet Group, KMS, Parameter Group
  └── live/                        # Root modules — separate state files per layer & env!
      ├── prod/
      │   ├── 01-network/          # State: prod/network.tfstate (changes rarely)
      │   ├── 02-data-rds-sqs/     # State: prod/data.tfstate    (high protection)
      │   └── 03-apps/             # State: prod/apps.tfstate    (changes frequently)
      └── staging/
          └── ...
```

- **Layered State Architecture:** Putting `01-network`, `02-data`, and `03-apps` in **separate state files** ensures a bad `03-apps` deploy cannot accidentally touch `prod` VPC routes or RDS Multi-AZ instances—and `plan` runs in 5 seconds instead of 5 minutes.
- **Terraform Workspaces (`terraform workspace select prod`) vs. Directory Separation:**
  - CLI workspaces share the **exact same HCL code and backend bucket**, differing only by state key (`env:/prod/...`). Good for ephemeral PR preview environments, **risky for `staging` vs `prod`** because one wrong `workspace select` or unguarded `var.env` hits production, and you cannot easily promote tested HCL changes progressively from `staging` → `prod`.
  - **Directory / Repo-Branch Separation** (or Terragrunt) makes environment differences explicit in Git diffs and enforces separate AWS Account / IAM credentials per environment.

---

### 2.5 GitOps Conceptual Workflow (Terraform vs. ArgoCD)

IaC provisions the **cluster and cloud primitives**; **GitOps** continuously reconciles **Kubernetes workloads** inside the cluster.

```text
  [ Infra Repo (Terraform) ] ──(CI Push: plan + apply)──► AWS VPC, RDS PG 16, SQS, EKS 1.31
                                                                   │
  [ App Config Repo (K8s/Helm) ] ◄──(Pull / Poll every 3m)── [ ArgoCD inside EKS ]
                                                                   │
                                                            Reconciles order-service
                                                            & payment-service Pods
```

- **Push-based CI (`terraform apply` / `kubectl apply`):** CI pipeline pushes changes outward and needs admin credentials to AWS/EKS.
- **Pull-based GitOps (ArgoCD / Flux):** An operator *inside* the EKS cluster watches the Git config repo and continuously reconciles cluster state back to Git—even auto-healing manual `kubectl edit` drift without exposing EKS admin credentials to external CI runners.
- **Common Production Split:** Use **Terraform** (PR-gated push CI) for stateful cloud infra (VPC, IAM, RDS, SQS, EKS cluster), and **ArgoCD** (pull GitOps) for Kubernetes Deployments, ConfigMaps, HPA, and Istio/Ingress routes.

---

## 3. Practical Code / Config Examples

### 3.1 Terraform 1.9 Production Layer (`live/prod/03-apps/main.tf`)

```hcl
terraform {
  required_version = "~> 1.9.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.70"
    }
  }

  # Remote state with KMS encryption and DynamoDB lock table
  backend "s3" {
    bucket         = "ecommerce-terraform-state-prod"
    key            = "prod/03-apps/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    kms_key_id     = "alias/terraform-state-key"
    dynamodb_table = "ecommerce-terraform-locks"
  }
}

provider "aws" {
  region = "us-east-1"
  default_tags {
    tags = {
      Environment = "prod"
      ManagedBy   = "terraform"
      Domain      = "ecommerce-checkout"
    }
  }
}

# Read VPC/Subnet IDs via Data Sources (decoupled from 01-network state file!)
data "aws_vpc" "main" {
  tags = { Name = "ecommerce-prod-vpc" }
}

data "aws_subnets" "private_app" {
  filter {
    name   = "vpc-id"
    values = [data.aws_vpc.main.id]
  }
  tags = { Tier = "private-app" }
}

# Reusable module for order-service on ECS Fargate
module "order_service" {
  source = "../../../modules/ecs-service"

  service_name       = "order-service"
  image              = "${var.ecr_registry}/order-service:${var.order_service_sha}" # Immutable SHA!
  cpu                = 1024
  memory             = 2048
  desired_count      = 3
  subnet_ids         = data.aws_subnets.private_app.ids
  health_check_path  = "/actuator/health/readiness"
  kms_secrets_arn    = data.aws_secretsmanager_secret.order_db.arn
}

# Safe refactor without destroying live payment-service queues
moved {
  from = aws_sqs_queue.payment_events
  to   = module.payment_service.aws_sqs_queue.events
}

# Declarative import of an existing ClickOps S3 receipts bucket (Terraform 1.5+)
import {
  to = aws_s3_bucket.payment_receipts
  id = "ecommerce-prod-payment-receipts"
}

resource "aws_s3_bucket" "payment_receipts" {
  bucket = "ecommerce-prod-payment-receipts"
}
```

### 3.2 Protecting Stateful Resources (`prevent_destroy`)

```hcl
resource "aws_db_instance" "orders_pg" {
  identifier     = "ecommerce-orders-prod"
  engine         = "postgres"
  engine_version = "16.4"
  instance_class = "db.r6g.large"
  multi_az       = true

  lifecycle {
    prevent_destroy = true # Hard safety brake: Terraform aborts if any change tries to destroy RDS!
    ignore_changes  = [engine_version] # Let AWS minor auto-upgrades happen without drift noise
  }
}
```

---

## 4. Trade-offs & Comparisons

### 4.1 Terraform vs. AWS CloudFormation vs. AWS CDK

| Dimension | **Terraform (1.9)** | **AWS CloudFormation (CFN)** | **AWS CDK (v2)** |
|-----------|---------------------|------------------------------|------------------|
| **Cloud Scope** | **Multi-cloud + SaaS** (AWS, K8s, Datadog, Kafka, GitHub in one graph) | **AWS-only** | **AWS-only** (synthesizes to CloudFormation templates) |
| **Authoring Language** | HCL (purpose-built, constrained, readable) | YAML / JSON (verbose, painful loops/conditionals) | TypeScript, **Java**, Python, Go (full OOP, unit-testable constructs) |
| **State Management** | Explicit `terraform.tfstate` (you manage S3 + locking + drift) | **AWS-managed** inside CloudFormation stacks (zero state bucket setup) | AWS-managed via synthesized CloudFormation stacks |
| **Preview & Diff** | Excellent (`terraform plan` clearly flags `-/+` replacements) | Change Sets (clunky for nested stacks) | `cdk diff` (clear, maps constructs to CFN changes) |
| **Rollback on Failure** | **Does NOT auto-rollback** partial `apply`; leaves valid resources created and stops | **Automatic stack rollback** to last known good state on failure | Automatic via CloudFormation rollback |
| **Best Use Case** | Platform teams managing AWS + EKS + K8s + Datadog/Confluent uniformly | Strict AWS-only shops wanting zero state-infra maintenance | App-centric teams building AWS serverless/ECS stacks in TypeScript/Java |

*(Note on Licensing: Terraform 1.6+ uses BSL 1.1; **OpenTofu** is the Linux Foundation open-source fork with identical HCL compatibility and native state encryption.)*

---

## 5. ⚠️ Gotchas & Production Traps

> **⚠️ Gotcha 1 — Destructive Replacement (`-/+`) on Stateful Resources:**  
> Changing an immutable AWS property—such as `aws_db_instance.identifier`, `availability_zone`, or `subnet_ids` on an RDS Subnet Group—causes Terraform to plan **`-/+ destroy and recreate`**, wiping production data! **Fix:** Always inspect `plan` for `-/+` in PR reviews and enforce `lifecycle { prevent_destroy = true }` on RDS, S3, DynamoDB, and KMS keys.

> **⚠️ Gotcha 2 — Secrets Leak Inside `terraform.tfstate`:**  
> Marking an input variable `sensitive = true` hides it from CLI stdout, **NOT from `terraform.tfstate`**—where passwords and keys are stored in plaintext JSON! **Fix:** Generate DB secrets via AWS Secrets Manager (`manage_master_user_password = true` on RDS), encrypt S3 state with KMS, and restrict state bucket IAM access strictly to CI roles.

> **⚠️ Gotcha 3 — Monolithic State Blast Radius & Timeout:**  
> Putting VPC, RDS, EKS, and 15 microservices in one `terraform.tfstate` means a developer tweaking `order-service` CPU limits triggers hundreds of AWS API refresh calls, locks out all other teams, and risks accidental RDS/VPC edits. **Fix:** Split state by **environment × change cadence** (`01-network`, `02-data`, `03-apps`).

> **⚠️ Gotcha 4 — Running `terraform apply -auto-approve` Without a Saved Plan:**  
> Running `plan` on PR open and `apply -auto-approve` hours later on merge can apply an unexpected diff if AWS state drifted or another PR merged in between. **Fix:** Save `plan -out=tfplan` after merge and run `apply tfplan` (or use Atlantis / Spacelift / Terraform Cloud).

---

## 6. 🎯 Interview Tips (14 YoE Framing)

> **🎯 Interview Tip — Terraform vs. CloudFormation / CDK:**  
> *"CloudFormation removes state-management overhead and gives automatic failure rollbacks, and CDK lets Java/TypeScript teams write typed abstractions—but both lock you to AWS. In heterogeneous environments running AWS + EKS + Confluent Kafka + Datadog + PagerDuty, Terraform gives us a single dependency graph and reviewable `plan` across the entire platform."*

> **🎯 Interview Tip — Structuring Safe Production IaC:**  
> *"The biggest IaC failures aren't HCL bugs—they're blast-radius and state hygiene failures. We isolate state per environment and change cadence (network vs. stateful data vs. apps), enforce S3 KMS encryption + locking, put `prevent_destroy = true` on RDS/S3, run nightly drift-detection plans, and hand off Kubernetes workload reconciliation to ArgoCD via GitOps."*
