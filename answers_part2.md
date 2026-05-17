# DevOps Interview Answers — Part 2
## Sections 4–7: Helm, Terraform, CI/CD, GitOps

---

## SECTION 4: HELM / KUSTOMIZE QUESTIONS

---

### Q46. What is Helm?

**Simple Interview Answer:**
Helm is the package manager for Kubernetes. It bundles Kubernetes YAML manifests into a reusable, versioned package called a chart. Helm allows you to deploy complex applications with a single command, manage environment-specific configuration through values files, upgrade and rollback releases easily, and share charts across teams via chart repositories.

**Real-Time Example:**
Without Helm: You have 10 YAML files for one microservice — deployment, service, ingress, HPA, configmap, secret, serviceaccount, role, rolebinding, network policy. Managing these for 3 environments manually is error-prone.

With Helm:
```bash
# Install in production
helm upgrade --install payment-service ./charts/payment-service \
  -f values.prod.yaml --namespace production

# Same chart, different values for dev
helm upgrade --install payment-service ./charts/payment-service \
  -f values.dev.yaml --namespace dev
```

**Key Points to Remember:**
- Chart = collection of K8s YAML templates + values
- Release = a running instance of a chart in the cluster
- values.yaml = default configuration
- Override values with `-f custom-values.yaml` or `--set key=value`
- Helm keeps release history for rollbacks
- Helm Hub / ArtifactHub = public chart repository

**Best Interview Line:**
"Helm is to Kubernetes what apt/yum is to Linux — it manages complex application deployments as versioned packages with upgrade and rollback capabilities."

**Common Follow-Up Questions:**
- What is a Helm repository? → A collection of charts hosted at a URL (like ArtifactHub, your own Nexus/S3)
- What is `helm template`? → Renders Helm templates to plain YAML without installing — useful for debugging
- What is Helmfile? → Tool to manage multiple Helm releases declaratively in one file

---

### Q47. Why do we use Helm charts?

**Simple Interview Answer:**
We use Helm charts to avoid copy-pasting YAML across environments and microservices. Helm provides: templating (dynamic values using Go templates), reusability (same chart for dev/staging/prod with different values), versioning (track chart versions alongside app versions), dependency management (one chart can depend on other charts like MySQL or Redis), and easy upgrade/rollback of entire application stacks.

**Real-Time Example:**
20 microservices, 3 environments = 60 separate deployment sets without Helm.
With Helm: 1 generic chart template, 20 values files, 3 environment override files.
Chart version 1.2.0 + app image v3.1.0 — fully reproducible.

If a deployment breaks: `helm rollback service-name 2` — instantly back to previous release.

**Key Points to Remember:**
- Avoid duplication: one chart for all similar microservices
- Environment config: values files per environment
- Audit trail: `helm history release-name` shows all deployments
- Dependencies: `Chart.yaml` can depend on other charts (subcharts)
- CI/CD: `helm upgrade --install` is idempotent — install if not exists, upgrade if exists
- `--atomic` flag: rolls back automatically if upgrade fails

**Best Interview Line:**
"Without Helm, Kubernetes YAML becomes a maintenance nightmare at scale — Helm turns 200 YAML files into a single versioned, parameterized package."

**Common Follow-Up Questions:**
- What is the difference between Helm 2 and Helm 3? → Helm 3 removed Tiller (server-side component), more secure
- What is a subchart? → A chart that is a dependency of a parent chart
- When would you not use Helm? → Simple one-off resources or when Kustomize is preferred for patching existing manifests

---

### Q48. Explain values.yaml.

**Simple Interview Answer:**
`values.yaml` is the default configuration file for a Helm chart. It contains all the configurable parameters — image name, tag, replica count, resource limits, environment variables, service type, ingress settings, etc. Templates in the chart reference these values using `{{ .Values.key }}`. Users can override defaults by passing a custom values file (`-f override.yaml`) or individual values (`--set key=value`).

**Real-Time Example:**
```yaml
# values.yaml (defaults)
replicaCount: 1
image:
  repository: "my-ecr/payment-service"
  tag: "latest"
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 8080

ingress:
  enabled: true
  host: "api.example.com"

resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 500m
    memory: 512Mi
```

In template:
```yaml
replicas: {{ .Values.replicaCount }}
image: {{ .Values.image.repository }}:{{ .Values.image.tag }}
```

Production override:
```yaml
# values.prod.yaml
replicaCount: 3
image:
  tag: "v2.1.0"
resources:
  requests:
    cpu: 500m
    memory: 512Mi
```

**Key Points to Remember:**
- values.yaml = defaults; override files for each environment
- Values are accessed with `{{ .Values.keyName }}`
- Nested values: `{{ .Values.image.tag }}`
- `helm show values <chart>` to see all available values
- Use `required` function: `{{ required "value missing" .Values.db.password }}`
- Never put secrets in values.yaml committed to Git

**Best Interview Line:**
"values.yaml is the contract between the chart and the deployer — it defines every tunable knob, and good charts make all important settings configurable through values."

**Common Follow-Up Questions:**
- How do you validate values.yaml? → JSON Schema validation in `values.schema.json` inside chart
- How do you merge multiple values files? → `-f values.yaml -f values.prod.yaml` — later files override earlier
- What is .Values vs .Chart vs .Release? → Values = user config; Chart = chart metadata; Release = release info

---

### Q49. How do you manage different values for dev/stg/prod?

**Simple Interview Answer:**
I maintain separate values files per environment and commit them to Git. The base `values.yaml` has defaults. Environment-specific files override only what changes. In CI/CD, the pipeline passes the correct values file based on which branch or environment is being deployed.

**Real-Time Example:**
```
charts/
  payment-service/
    Chart.yaml
    values.yaml          # base defaults
    values.dev.yaml      # dev overrides: low resources, 1 replica
    values.staging.yaml  # staging: medium resources, 2 replicas
    values.prod.yaml     # prod: high resources, 3 replicas, HPA enabled
```

```bash
# Dev deployment
helm upgrade --install payment-service . -f values.yaml -f values.dev.yaml

# Prod deployment (CI/CD)
helm upgrade --install payment-service . -f values.yaml -f values.prod.yaml \
  --set image.tag=${DOCKER_TAG}
```

**Key Points to Remember:**
- Base values.yaml = common defaults
- Override files: only environment-specific differences
- Keep prod values in Git — version controlled, reviewable
- Image tag: always passed dynamically from CI/CD (`--set image.tag=v1.2.3`)
- Never use `latest` tag in production
- ArgoCD Helm: specify values files per Application

**Best Interview Line:**
"Environment-specific values files in Git give you full version control over what each environment runs — any change to prod values goes through code review, not a manual kubectl command."

**Common Follow-Up Questions:**
- How do you handle env-specific secrets? → Not in values files — use External Secrets Operator
- What if a value is needed in all environments? → Put it in base values.yaml
- How does ArgoCD handle multiple values files? → `helm.valueFiles` in Application spec

---

### Q50. Difference between Helm and Kustomize.

**Simple Interview Answer:**
- **Helm:** Template-based. Uses Go templates to generate YAML from values. Better for packaging and distributing reusable applications. Has versioning, releases, rollback, and dependency management. More powerful but more complex.
- **Kustomize:** Overlay-based (patch). Starts with base YAML and applies patches per environment. No templating language. Simpler, built into kubectl (`kubectl apply -k`). Better for managing your own YAML with environment-specific overlays.

**Real-Time Example:**
Helm: You are publishing a database operator chart used by 50 teams. They install it with custom values. Helm's package management and versioning makes this manageable.

Kustomize:
```
base/
  deployment.yaml (2 replicas, small resources)
overlays/
  prod/
    kustomization.yaml (patches deployment to 5 replicas, large resources)
  dev/
    kustomization.yaml (patches deployment to 1 replica)
```
No templates, just patches on top of base YAML.

**Key Points to Remember:**
- Helm: templates + values, packaged distribution, versioning, rollback
- Kustomize: base + patches, no templating, built into kubectl
- Use Helm for: complex apps, public distribution, when you need rollback
- Use Kustomize for: simpler apps, pure patching, when you prefer no templates
- ArgoCD supports both natively
- They can be combined: Helm for base, Kustomize for final patches

**Best Interview Line:**
"Helm is better when you need to package and distribute something reusable; Kustomize is better when you own the YAML and just need environment-specific patches."

**Common Follow-Up Questions:**
- Can you use Kustomize with Helm? → Yes, `helmCharts` field in kustomization.yaml
- What is a Kustomize patch? → Strategic Merge Patch or JSON Patch applied on top of base YAML
- Which does ArgoCD prefer? → Supports both — choose based on team preference

---

### Q51. How do you upgrade a Helm release?

**Simple Interview Answer:**
Use `helm upgrade` command. It applies the new chart version or values to the existing release. Helm creates a new revision in the release history.

```bash
# Upgrade with new image tag
helm upgrade payment-service ./charts/payment-service \
  --set image.tag=v2.0.0 \
  -n production

# Upgrade with values file
helm upgrade payment-service ./charts/payment-service \
  -f values.prod.yaml \
  -n production

# Upgrade or install if not exists
helm upgrade --install payment-service ./charts/payment-service \
  -f values.prod.yaml \
  -n production

# Atomic: rollback automatically if upgrade fails
helm upgrade --install --atomic payment-service ./charts/payment-service \
  -f values.prod.yaml
```

**Real-Time Example:**
New release v2.0 is ready:
```bash
helm upgrade payment-service ./charts/payment-service \
  --set image.tag=v2.0 \
  -f values.prod.yaml \
  -n production \
  --atomic --timeout 5m

# If pods fail to start in 5 minutes, --atomic rolls back automatically
# Check history
helm history payment-service -n production
```

**Key Points to Remember:**
- `--install`: install if not exists (idempotent)
- `--atomic`: auto-rollback if upgrade fails within timeout
- `--dry-run`: preview changes without applying
- Always specify `-n namespace` to avoid default namespace confusion
- Check `helm list` to see current releases
- After upgrade: `kubectl rollout status deployment/<name>` to verify

**Best Interview Line:**
"I always use `--atomic` in production Helm upgrades — if new pods fail to become ready within the timeout, it automatically rolls back without any manual intervention."

**Common Follow-Up Questions:**
- What is the difference between `helm upgrade` and `helm install`? → Install: first time; Upgrade: subsequent; `--install` flag combines both
- How do you see what changed in an upgrade? → `helm diff upgrade` plugin shows diff before applying
- What is `helm test`? → Runs test pods defined in the chart to verify the release

---

### Q52. How do you rollback a Helm deployment?

**Simple Interview Answer:**
Helm keeps a history of all releases. Use `helm rollback` to revert to a previous revision.

```bash
# View release history
helm history payment-service -n production

# Rollback to previous release
helm rollback payment-service -n production

# Rollback to specific revision
helm rollback payment-service 3 -n production

# Check rollback status
kubectl rollout status deployment/payment-service -n production
```

**Real-Time Example:**
Revision 5 (v2.0) deployed → errors in payment processing:
```bash
helm history payment-service -n production
# REVISION  STATUS      DESCRIPTION
# 4         superseded  upgrade complete
# 5         deployed    upgrade complete (CURRENT - BROKEN)

helm rollback payment-service 4 -n production
# Rolls back to revision 4 (v1.9)
# Kubernetes gradually replaces v2.0 pods with v1.9 pods
# ~2 minutes, zero downtime
```

**Key Points to Remember:**
- Helm keeps last N revisions (configurable with `--history-max`)
- Rollback = new revision (not delete of current) — Helm tracks it
- Rollback triggers Kubernetes rolling update (zero downtime)
- In GitOps (ArgoCD): Helm rollback should sync back in Git too
- `helm rollback` works on Helm metadata, K8s does the actual pod rolling
- Always verify after rollback: `helm list` + `kubectl get pods`

**Best Interview Line:**
"Helm rollback is one of the most valuable features in production — within 2 minutes you can safely revert a bad deployment to the last known good state without any downtime."

**Common Follow-Up Questions:**
- What is the default history limit for Helm? → 10 revisions
- Does Helm rollback affect PVCs? → No, PVCs are not managed by Helm rollback
- What if Helm rollback fails? → Investigate with `helm status` and `kubectl describe`

---

### Q53. How do you template environment variables in Helm?

**Simple Interview Answer:**
Environment variables are defined in the Deployment template and sourced from values.yaml. Use Go template syntax to inject values.

```yaml
# In deployment template (templates/deployment.yaml)
env:
  - name: DB_HOST
    value: {{ .Values.config.dbHost | quote }}
  - name: LOG_LEVEL
    value: {{ .Values.config.logLevel | default "INFO" | quote }}
  - name: APP_ENV
    value: {{ .Values.environment | quote }}
  # From ConfigMap
  - name: MAX_CONNECTIONS
    valueFrom:
      configMapKeyRef:
        name: {{ include "app.fullname" . }}-config
        key: MAX_CONNECTIONS
  # From Secret
  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: {{ include "app.fullname" . }}-secret
        key: DB_PASSWORD
```

**Real-Time Example:**
```yaml
# values.yaml
config:
  dbHost: "rds-dev.us-east-1.rds.amazonaws.com"
  logLevel: "DEBUG"
environment: "dev"

# values.prod.yaml (overrides)
config:
  dbHost: "rds-prod.us-east-1.rds.amazonaws.com"
  logLevel: "WARN"
environment: "prod"
```
In prod deployment: DB_HOST = `rds-prod.us-east-1.rds.amazonaws.com`, LOG_LEVEL = `WARN`.

**Key Points to Remember:**
- Use `| quote` to wrap string values in quotes (prevents YAML parsing issues)
- Use `| default "value"` for fallback if value not set
- Never hardcode secrets in templates — use secretKeyRef
- ConfigMaps for non-sensitive config, Secrets for sensitive
- `envFrom: configMapRef` to load all ConfigMap keys as env vars at once
- `helm template` to preview rendered YAML before deploying

**Best Interview Line:**
"Templating env vars in Helm separates configuration from code — the same chart works in every environment, just with different values injected at deploy time."

**Common Follow-Up Questions:**
- How do you handle optional env vars? → `{{ if .Values.optionalVar }}` conditional block
- What is `envFrom` vs `env`? → `envFrom` loads all keys from ConfigMap/Secret; `env` loads specific keys
- How do you handle multiline config values? → Use ConfigMap with file mount instead of env var

---

### Q54. How do you manage secrets with Helm?

**Simple Interview Answer:**
I do NOT store real secrets in values.yaml or Helm chart files — they would end up in Git or Helm release history (stored in Kubernetes Secrets base64 encoded). Instead, I use one of these approaches:
1. **External Secrets Operator:** Secrets in AWS Secrets Manager → synced to K8s Secret → Helm chart references the K8s Secret by name
2. **Helm Secrets plugin:** Encrypts values using SOPS/KMS before committing to Git
3. **CI/CD injection:** Pass secret values via `--set` from CI/CD environment variables (pipeline secrets)

**Real-Time Example:**
Approach 1 (External Secrets Operator):
```yaml
# ExternalSecret CR (managed separately, not in Helm chart)
spec:
  secretStoreRef:
    name: aws-secrets-store
  target:
    name: payment-db-secret
  data:
    - secretKey: DB_PASSWORD
      remoteRef:
        key: /prod/payment/db
        property: password
```
Helm chart just references: `secretKeyRef: name: payment-db-secret, key: DB_PASSWORD`

The actual secret value lives in AWS Secrets Manager, never in Git.

**Key Points to Remember:**
- Never put real secrets in values.yaml → ends up in Git and Helm history
- External Secrets Operator: best practice for K8s + AWS
- Helm Secrets plugin + SOPS: encrypts secrets in Git with KMS key
- CI/CD `--set` injection: works but secrets in pipeline logs risk
- Helm release history is stored as K8s Secrets — base64 accessible to cluster admins
- ArgoCD + External Secrets: standard production pattern

**Best Interview Line:**
"The golden rule with Helm and secrets: the chart should only reference secret names — the actual secret values must always come from a proper secrets management system, never from Git."

**Common Follow-Up Questions:**
- What is SOPS? → Mozilla tool to encrypt files using KMS/PGP — used with Helm Secrets plugin
- Can Helm history expose secrets? → Yes, if `--set` was used with secret values — stored in K8s Secret (base64)
- What is the Sealed Secrets alternative? → Bitnami Sealed Secrets: encrypts K8s Secret for Git storage, decrypted only by controller in cluster

---

### Q55. What issues have you faced with Helm in production?

**Simple Interview Answer:**
Common Helm issues I have faced:
1. **Chart rendering errors:** Template syntax errors caught only at deploy time → use `helm template --debug` locally
2. **Dependency version mismatch:** Subchart versions not pinned → chart worked in dev but broke in prod
3. **Release stuck in pending-upgrade:** Failed upgrade left release in bad state → use `helm rollback` or manually reset state
4. **values.yaml not overriding:** Wrong key name or YAML indent issue → values silently ignored
5. **Helm release history bloat:** Old revisions using cluster memory → set `--history-max 5`

**Real-Time Example:**
Production issue: Helm upgrade was stuck because a pre-upgrade hook job had failed silently. The next `helm upgrade` failed with "another operation is in progress." Fix: `kubectl delete secret sh.helm.release.v1.payment-service.v4 -n production` after ensuring the cluster state was correct. Then re-ran upgrade. Added `--cleanup-on-fail` flag to all future upgrades.

**Key Points to Remember:**
- `helm upgrade --cleanup-on-fail`: removes new resources if upgrade fails
- `helm rollback` if release is in `failed` state
- `helm get manifest <release>`: see what Helm last deployed
- Pin subchart versions in `Chart.lock`
- Run `helm lint` in CI before deploying
- `helm diff` plugin: preview changes before upgrading

**Best Interview Line:**
"Helm issues in production are mostly preventable — linting in CI, pinned dependencies, `--atomic` flag, and `helm diff` before every upgrade catches problems before they reach production."

**Common Follow-Up Questions:**
- How do you debug a failed Helm upgrade? → `helm status`, `kubectl describe pod`, `kubectl get events`
- What is `helm get`? → Shows manifest, values, hooks, or notes for a deployed release
- How do you delete a Helm release? → `helm uninstall release-name -n namespace`

---

## SECTION 5: TERRAFORM / IAC QUESTIONS

---

### Q56. What is Terraform?

**Simple Interview Answer:**
Terraform is an open-source Infrastructure as Code tool by HashiCorp. It allows you to define cloud infrastructure (AWS, Azure, GCP, Kubernetes) in declarative configuration files (.tf files), and then create, update, or destroy that infrastructure using simple commands. Terraform tracks the current state of infrastructure in a state file and only makes changes needed to reach the desired configuration.

**Real-Time Example:**
Without Terraform: Click through AWS Console to create VPC, subnets, EC2 instances, security groups. If you need to replicate for another environment, click everything again. No version control, no audit trail.

With Terraform:
```hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
  tags = { Name = "production-vpc" }
}
```
```bash
terraform plan   # shows what will be created
terraform apply  # creates the VPC
```
Same code → same VPC every time. Version controlled in Git. Peer-reviewed before apply.

**Key Points to Remember:**
- Declarative: you define the desired state, Terraform figures out how to get there
- State file: tracks current infrastructure state
- Plan: preview changes before applying (no surprises)
- Providers: plugins for each cloud/service (AWS, Azure, Kubernetes)
- Modules: reusable infrastructure components
- HCL (HashiCorp Configuration Language): human-readable config format

**Best Interview Line:**
"Terraform turned our cloud infrastructure from undocumented clicking in the console to version-controlled, reviewed, and reproducible code — exactly like how we treat application code."

**Common Follow-Up Questions:**
- What is the difference between Terraform and CloudFormation? → Terraform: multi-cloud, better modules; CloudFormation: AWS-only, tighter AWS integration
- What is Terraform Cloud? → HashiCorp's SaaS for remote state, runs, and team collaboration
- What is OpenTofu? → Open-source fork of Terraform after BSL license change

---

### Q57. Explain Terraform provider, resource, variable, output, module.

**Simple Interview Answer:**
- **Provider:** Plugin that lets Terraform manage a specific platform (AWS, Azure, K8s). Configured with credentials and region.
- **Resource:** A specific infrastructure component to manage (aws_vpc, aws_instance, aws_rds_cluster).
- **Variable:** Input parameter to make configuration reusable (like function parameters).
- **Output:** Exports values from Terraform for use by other modules or pipelines (like a function return value).
- **Module:** A reusable package of Terraform resources grouped together. Like a function that creates a full VPC or EKS cluster.

**Real-Time Example:**
```hcl
# Provider
provider "aws" { region = var.aws_region }

# Variable
variable "environment" { default = "dev" }
variable "aws_region" { default = "us-east-1" }

# Resource
resource "aws_s3_bucket" "app_data" {
  bucket = "my-app-${var.environment}-data"
}

# Output
output "bucket_name" {
  value = aws_s3_bucket.app_data.bucket
}

# Module
module "vpc" {
  source     = "./modules/vpc"
  cidr_block = "10.0.0.0/16"
  environment = var.environment
}
```

**Key Points to Remember:**
- Provider = authentication + API endpoint for cloud
- Resource = individual infrastructure object
- Variable: input; Output: return value
- Module: group of resources, reusable across projects
- Reference resource attributes: `aws_s3_bucket.app_data.arn`
- Data source: read existing resources (`data "aws_vpc" "existing"`)

**Best Interview Line:**
"These five building blocks are all you need to describe any infrastructure in Terraform — providers authenticate, resources define, variables parameterize, outputs expose, and modules reuse."

**Common Follow-Up Questions:**
- What is a data source vs resource? → Data source: read-only, fetch existing resource info; Resource: managed by Terraform
- How do you pass output from one module to another? → `module.module_name.output_name`
- What is `terraform.tfvars`? → File that sets variable values automatically without `-var` flag

---

### Q58. What is Terraform state?

**Simple Interview Answer:**
Terraform state is a JSON file (`terraform.tfstate`) that tracks which real-world resources are managed by Terraform and maps them to your configuration. Terraform uses the state to determine what changes need to be made. Without state, Terraform would not know that the VPC it defined already exists in AWS and would try to create it again.

**Real-Time Example:**
```json
// terraform.tfstate (simplified)
{
  "resources": [{
    "type": "aws_vpc",
    "name": "main",
    "instances": [{
      "attributes": {
        "id": "vpc-0abc12345",
        "cidr_block": "10.0.0.0/16"
      }
    }]
  }]
}
```
Terraform sees your config (CIDR 10.0.0.0/16) + state (vpc-0abc12345 already exists with this CIDR) → no changes needed. If you change CIDR to 10.1.0.0/16 → state shows mismatch → Terraform plans to recreate VPC.

**Key Points to Remember:**
- State = source of truth for Terraform-managed infrastructure
- Local state: only fine for learning, never for team or production
- Remote state: S3 + DynamoDB for teams (shared + locked)
- Sensitive values (passwords) may be in state — protect it with S3 encryption + access control
- `terraform state list`: see all resources in state
- `terraform state show`: details of a specific resource
- Never edit state file manually — use `terraform state` commands

**Best Interview Line:**
"Terraform state is as critical as your database — it must be stored remotely, encrypted, locked during operations, and backed up, or you risk losing track of your entire infrastructure."

**Common Follow-Up Questions:**
- What happens if state is lost? → Terraform loses track of real resources; use `terraform import` to rebuild
- How do you refresh state? → `terraform refresh` or `terraform plan -refresh-only`
- What is state drift? → Real infrastructure changed outside Terraform; state no longer matches reality

---

### Q59. Why is remote state required?

**Simple Interview Answer:**
Remote state is required for team collaboration and safety. With local state, if two engineers run `terraform apply` simultaneously, they both start with the same state and their changes conflict, potentially corrupting the infrastructure. Remote state in S3 ensures everyone reads the latest state, and DynamoDB state locking ensures only one person can run apply at a time.

**Real-Time Example:**
```hcl
terraform {
  backend "s3" {
    bucket         = "my-company-terraform-state"
    key            = "production/eks/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "terraform-state-locks"
    encrypt        = true
  }
}
```
- State in S3 → versioned, encrypted, accessible to all team members with proper IAM
- DynamoDB lock table → when Alice runs `terraform apply`, Bob's apply is blocked with "Error acquiring the state lock"
- S3 versioning → if state is accidentally corrupted, restore previous version

**Key Points to Remember:**
- Remote backend = S3 (storage) + DynamoDB (locking)
- Prevents concurrent applies from corrupting state
- Enables team collaboration (shared state)
- S3 versioning: point-in-time recovery of state
- Encrypt state with KMS (contains sensitive resource attributes)
- Different state files per environment (different S3 key paths)

**Best Interview Line:**
"Local Terraform state is fine for learning but is a disaster waiting to happen in teams — remote state with locking is mandatory for any production infrastructure."

**Common Follow-Up Questions:**
- What other remote backends exist? → Terraform Cloud, Azure Blob Storage, GCS
- How do you create the S3 bucket for remote state? → Bootstrap: create manually or with a separate minimal Terraform config
- Can you share state across modules? → Yes, using `terraform_remote_state` data source

---

### Q60. How do you manage Terraform state locking?

**Simple Interview Answer:**
State locking prevents concurrent operations from corrupting the state. With S3 backend, DynamoDB is used for locking. When `terraform plan` or `terraform apply` starts, it writes a lock entry to the DynamoDB table. Other operations wait or fail until the lock is released. The lock is automatically released when the operation completes or can be manually released if stuck.

**Real-Time Example:**
```
# DynamoDB table: terraform-state-locks
# When Alice runs terraform apply:
Lock written: { LockID: "my-bucket/prod/terraform.tfstate", Operation: "OperationTypeApply" }

# If Bob tries to run apply at same time:
Error: Error acquiring the state lock
Lock Info: ID=xyz, Operation=OperationTypeApply, Who=alice@company.com

# After Alice's apply completes, lock is released automatically
# Bob can now run apply
```

If a lock is stuck (process killed mid-apply):
```bash
terraform force-unlock <LOCK_ID>
```

**Key Points to Remember:**
- DynamoDB table: single item per state file as lock
- Lock = prevents concurrent apply/plan on same state
- Automatically released on completion or error
- Force-unlock only when truly stuck (verify no real operation running first)
- Terraform Cloud: built-in locking without DynamoDB
- `-lock=false` flag: bypass locking (dangerous, use only in emergency)

**Best Interview Line:**
"State locking is the safety net for team Terraform workflows — without it, two simultaneous applies could create duplicate resources or put infrastructure in an inconsistent state."

**Common Follow-Up Questions:**
- What happens if force-unlock is used incorrectly? → Could let a concurrent apply run alongside, causing corruption
- What is the DynamoDB table schema needed? → Primary key: `LockID` (String)
- Does Terraform lock on `terraform plan`? → Yes, by default — uses a shared lock, not exclusive

---

### Q61. What is the use of terraform plan?

**Simple Interview Answer:**
`terraform plan` is a dry-run that shows exactly what Terraform will do — what resources will be created, changed, or destroyed — without actually making any changes. It compares the desired configuration (your .tf files) with the current state and produces a human-readable diff. Always run `plan` before `apply` to verify there are no unintended changes, especially in production.

**Real-Time Example:**
```bash
terraform plan -out=prod.tfplan

# Output shows:
# + aws_security_group.allow_http (to be created)
#
# ~ aws_instance.web (to be modified)
#   ~ instance_type: "t3.micro" → "t3.small"
#
# - aws_s3_bucket.old_backup (to be destroyed)
#
# Plan: 1 to add, 1 to change, 1 to destroy.
```
Before applying to production: review that the S3 bucket deletion is intentional, and that the instance type change is correct. Only then: `terraform apply prod.tfplan`

**Key Points to Remember:**
- `+` created, `~` updated, `-` destroyed, `-/+` replaced (destroy + create)
- `-out=filename.tfplan` saves plan to file — ensures apply uses exact same plan
- `terraform apply saved.tfplan` applies saved plan (no interactive confirmation)
- In CI/CD: plan in PR for review, apply after approval
- Destructions are most dangerous — always review `-` changes carefully
- `terraform plan -target=module.eks` to plan only specific resources

**Best Interview Line:**
"I treat `terraform plan` output like a code review — every destruction and modification must be intentional before I allow a production apply."

**Common Follow-Up Questions:**
- What is the difference between plan and apply? → Plan: preview, no changes; Apply: executes the changes
- How do you use plan in CI/CD? → Save plan output, post as PR comment, apply only after approval
- What does `-refresh=false` do in plan? → Skips refreshing state against real infrastructure (faster but may miss drift)

---

### Q62. Difference between count and for_each.

**Simple Interview Answer:**
- **count:** Creates N copies of a resource using an index (0, 1, 2...). Simple but removing an item in the middle renumbers indices and may cause unnecessary resource replacements.
- **for_each:** Creates resources from a map or set with named keys. Each resource is identified by its key, not an index. Adding/removing one item only affects that item, not others. Preferred for most use cases.

**Real-Time Example:**
```hcl
# count - list-based (fragile if order changes)
variable "buckets" { default = ["logs", "backups", "uploads"] }
resource "aws_s3_bucket" "example" {
  count  = length(var.buckets)
  bucket = var.buckets[count.index]
}
# Resources: aws_s3_bucket.example[0], [1], [2]

# for_each - map-based (stable keys)
variable "buckets" {
  default = {
    logs    = "us-east-1"
    backups = "us-west-2"
    uploads = "eu-west-1"
  }
}
resource "aws_s3_bucket" "example" {
  for_each = var.buckets
  bucket   = each.key
  # each.value = region
}
# Resources: aws_s3_bucket.example["logs"], ["backups"], ["uploads"]
```
If you remove "backups" from count list → "uploads" moves from index 2 to 1 → Terraform destroys+recreates it. With for_each → only "backups" is destroyed, "uploads" is untouched.

**Key Points to Remember:**
- count: use for identical, index-based resources
- for_each: use for uniquely-named resources with stable keys (preferred)
- `each.key` and `each.value` available in for_each
- `count.index` available in count
- Cannot use dynamic values (outputs of resources) with count or for_each directly
- for_each with a set: `toset(var.list)` converts list to set

**Best Interview Line:**
"I always prefer for_each over count because renaming or removing items in a count list triggers unnecessary destroys and recreates that can cause production downtime."

**Common Follow-Up Questions:**
- Can you use for_each with a list? → Convert to set: `for_each = toset(var.list)`
- When must you use count? → When you want conditional resource creation: `count = var.enabled ? 1 : 0`
- What is `dynamic` block? → Generates repeated nested blocks (like multiple ingress rules) dynamically

---

### Q63. How do you create reusable Terraform modules?

**Simple Interview Answer:**
A Terraform module is a directory with .tf files that encapsulates a set of related resources. To make it reusable: accept input via `variables.tf`, expose outputs via `outputs.tf`, and keep the module focused on one concern (VPC, EKS, RDS). Callers use the module with their own variable values.

**Real-Time Example:**
```
modules/
  vpc/
    main.tf       # vpc, subnets, igw, nat resources
    variables.tf  # cidr_block, environment, azs
    outputs.tf    # vpc_id, private_subnet_ids, public_subnet_ids
  eks/
    main.tf
    variables.tf  # cluster_name, vpc_id, subnet_ids
    outputs.tf    # cluster_endpoint, cluster_ca

environments/
  prod/
    main.tf:
      module "vpc" {
        source      = "../../modules/vpc"
        cidr_block  = "10.0.0.0/16"
        environment = "prod"
      }
      module "eks" {
        source     = "../../modules/eks"
        vpc_id     = module.vpc.vpc_id
        subnet_ids = module.vpc.private_subnet_ids
      }
```

**Key Points to Remember:**
- Each module: variables.tf, main.tf, outputs.tf minimum
- Single responsibility: one module per concern
- Version pin modules with `source = "../../modules/vpc"` or Git tag
- Pass outputs between modules: `module.vpc.vpc_id`
- Test modules with `terraform plan` in a test environment
- Use `terraform-docs` to auto-generate module documentation

**Best Interview Line:**
"Good Terraform modules are like good functions — they do one thing well, accept parameters, return useful outputs, and never need modification when used in a new environment."

**Common Follow-Up Questions:**
- How do you version modules? → Git tags + `source = "git::https://...?ref=v1.2.0"`
- What is Terraform Registry? → Public/private repository for Terraform modules
- How do you test Terraform modules? → Terratest (Go-based) or `terraform plan` in a sandbox

---

### Q64. How do you manage multiple environments in Terraform?

**Simple Interview Answer:**
I use separate state files per environment to ensure complete isolation. Two common approaches:
1. **Directory-based:** Separate folders for dev/staging/prod, each with their own state (most common, safest)
2. **Workspace-based:** Single config with `terraform workspace select prod` (simpler but shared backend, less isolation)

**Real-Time Example:**
Directory approach (recommended):
```
terraform/
  modules/         # reusable modules
  environments/
    dev/
      main.tf      # uses modules, dev variables
      backend.tf   # S3 key: "dev/terraform.tfstate"
      terraform.tfvars
    staging/
      backend.tf   # S3 key: "staging/terraform.tfstate"
    prod/
      backend.tf   # S3 key: "prod/terraform.tfstate"
      terraform.tfvars  # larger instance sizes, multi-AZ
```

CI/CD pipeline:
- PR merged to `dev` branch → apply to dev environment
- Manual approval → apply to staging → then prod

**Key Points to Remember:**
- Separate state files = separate blast radius (prod apply cannot affect dev state)
- Workspace approach: workspaces share the same module code but different state
- Always apply to lower environments first (dev → staging → prod)
- Use `terraform.tfvars` for environment-specific values
- Production should require manual approval + plan review
- Remote state: different S3 key prefix per environment

**Best Interview Line:**
"Environment isolation in Terraform means a mistake in dev never touches prod — separate directories with separate state files give me the strongest possible blast radius containment."

**Common Follow-Up Questions:**
- What is Terraform workspace? → Alternative to directory isolation; `terraform workspace new prod`
- Why prefer directory over workspace? → Directory isolation is cleaner and less confusing about which env is active
- How do you share resources between environments? → Use data sources to reference shared resources (like a shared VPC)

---

### Q65. What is lifecycle ignore_changes?

**Simple Interview Answer:**
`lifecycle ignore_changes` tells Terraform to ignore changes to specific resource attributes after the initial creation. This prevents Terraform from reverting changes made outside of Terraform (manual or by AWS automation) to those specific attributes.

**Real-Time Example:**
```hcl
resource "aws_eks_node_group" "workers" {
  cluster_name   = aws_eks_cluster.main.name
  instance_types = ["t3.medium"]
  scaling_config {
    desired_size = 3
    min_size     = 2
    max_size     = 10
  }

  lifecycle {
    ignore_changes = [
      scaling_config[0].desired_size  # Cluster Autoscaler manages this
    ]
  }
}
```
Without ignore_changes: Cluster Autoscaler changes desired_size to 5 → next `terraform plan` shows desired_size drift → Terraform would reset it to 3 → breaks autoscaling.

With ignore_changes: Terraform ignores desired_size after creation → Cluster Autoscaler manages it freely.

**Key Points to Remember:**
- Use when external tools (CA, ASG, AWS) manage specific attributes
- Common use: ASG desired_size, EKS node group desired_size, tags managed externally
- `ignore_changes = all` ignores all attribute changes (use carefully)
- Terraform still tracks the resource, just not specific fields
- Different from `prevent_destroy` (which blocks resource deletion)
- Review regularly — it can mask real configuration drift

**Best Interview Line:**
"lifecycle ignore_changes is the contract between Terraform and external automation — it says 'Terraform owns this resource, but hands off this specific attribute to something else'."

**Common Follow-Up Questions:**
- What is `prevent_destroy`? → Lifecycle rule that prevents `terraform destroy` from deleting a resource (protection for databases)
- What is `create_before_destroy`? → Create replacement before destroying the old one (zero downtime replacements)
- When to use ignore_changes with tags? → When AWS Config or Lambda auto-tags resources and Terraform keeps removing those tags

---

### Q66. What is depends_on?

**Simple Interview Answer:**
`depends_on` explicitly declares a dependency between resources when Terraform cannot infer it automatically. Normally, Terraform figures out dependencies from resource attribute references. But when a dependency exists without a direct attribute reference — for example, an IAM policy must be attached before an EKS cluster uses it — you use `depends_on` to force ordering.

**Real-Time Example:**
```hcl
resource "aws_iam_role_policy_attachment" "eks_worker_policy" {
  role       = aws_iam_role.worker.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKSWorkerNodePolicy"
}

resource "aws_eks_node_group" "workers" {
  cluster_name  = aws_eks_cluster.main.name
  node_role_arn = aws_iam_role.worker.arn

  depends_on = [
    aws_iam_role_policy_attachment.eks_worker_policy  # must be attached BEFORE node group
  ]
}
```
Without depends_on: Node group might try to start before the required IAM policy is attached → nodes fail to join cluster.

**Key Points to Remember:**
- Use when dependency is implicit (no direct attribute reference)
- Creates a hard ordering requirement in the execution graph
- Overusing depends_on slows down Terraform (reduces parallelism)
- Module-level depends_on: entire module waits for specified resources
- Most dependencies are auto-detected — only add depends_on when necessary
- Common use: IAM policies before resources, VPC before subnets (usually auto-detected)

**Best Interview Line:**
"depends_on is a last resort in Terraform — if you can express the dependency through attribute references, that is always better because it self-documents the relationship."

**Common Follow-Up Questions:**
- What is the difference between depends_on and resource references? → Attribute reference is implicit dependency; depends_on is explicit ordering without data passing
- Can you use depends_on on modules? → Yes, `depends_on = [module.vpc]` makes a module wait
- Does depends_on affect destroy order? → Yes, it reverses for destroy (destroys dependent resource first)

---

### Q67. How do you import existing AWS resources into Terraform?

**Simple Interview Answer:**
`terraform import` brings an existing AWS resource under Terraform management by adding it to the state file. After importing, you must write the corresponding Terraform configuration manually or verify the generated one. The import only updates state — it does not create .tf code automatically (though `terraform import` now supports config generation in Terraform 1.5+).

**Real-Time Example:**
```bash
# Existing VPC with ID vpc-0abc12345 was created manually
# Step 1: Write the resource block in main.tf
# resource "aws_vpc" "main" { ... }

# Step 2: Import into state
terraform import aws_vpc.main vpc-0abc12345

# Step 3: Run plan to verify no drift
terraform plan  # should show "No changes"

# Step 4: If plan shows changes, update .tf to match actual config
```

In Terraform 1.5+:
```hcl
import {
  to = aws_vpc.main
  id = "vpc-0abc12345"
}
```
Then `terraform plan` generates the config automatically.

**Key Points to Remember:**
- Import adds resource to state but does not create .tf code (pre-1.5)
- After import, always run `terraform plan` to verify no unintended changes
- Resource ID format varies: VPC = vpc-xxx, S3 = bucket-name, EKS = cluster-name
- Bulk import: `terraform import` is one resource at a time (use Terraformer or AWS provider import block for bulk)
- Cannot import resources not supported by the provider
- Importing is a one-time operation — after import, Terraform manages the resource

**Best Interview Line:**
"Importing existing resources is how I bring legacy 'click-ops' infrastructure under Terraform control — it is the first step in converting a manually managed environment to fully code-managed."

**Common Follow-Up Questions:**
- What is Terraformer? → Tool that reverse-engineers existing infrastructure into Terraform code + state
- What happens if you don't write the .tf config after import? → Next plan will want to destroy the resource
- Can you import resources across providers? → No, each resource is tied to a specific provider

---

### Q68. How do you handle secrets in Terraform?

**Simple Interview Answer:**
Secrets in Terraform must never be stored in .tf files or .tfvars files committed to Git. Approaches:
1. **Environment variables:** `export TF_VAR_db_password="secret"` — Terraform reads it
2. **AWS Secrets Manager data source:** Fetch secrets at plan/apply time from Secrets Manager
3. **HashiCorp Vault:** Provider reads secrets from Vault
4. **CI/CD secrets injection:** Pipeline stores secrets securely and passes them as `-var` or env vars

**Real-Time Example:**
```hcl
# Option 1: Read from Secrets Manager (no hardcoding)
data "aws_secretsmanager_secret_version" "db_pass" {
  secret_id = "/prod/rds/password"
}

resource "aws_db_instance" "main" {
  password = data.aws_secretsmanager_secret_version.db_pass.secret_string
}
```
```bash
# Option 2: Environment variable injection in CI/CD
export TF_VAR_db_password="${DB_PASSWORD}"  # from CI/CD secret store
terraform apply
```

**Key Points to Remember:**
- Never commit secrets to Git (even in .tfvars files)
- State file may contain secrets — encrypt S3 with KMS, restrict access
- AWS data sources: fetch at runtime, not stored in code
- `sensitive = true` on variable/output: Terraform masks value in logs
- `.gitignore`: always add `*.tfvars`, `*.tfstate`, `.terraform/`
- Vault provider: enterprise-grade secret injection for Terraform

**Best Interview Line:**
"The Terraform state file is a potential secret store by accident — I encrypt it with KMS, restrict access with IAM, and never pass secrets as hardcoded values in configuration."

**Common Follow-Up Questions:**
- How do you mark a variable as sensitive? → `sensitive = true` in variable block — value masked in output
- What if state contains a DB password? → It does — encrypt state with KMS, restrict S3 access
- Can you use SOPS with Terraform? → Yes, with the SOPS provider or pre-processing encrypted tfvars

---

### Q69. How do you troubleshoot Terraform dependency errors?

**Simple Interview Answer:**
Dependency errors usually happen when a resource tries to use an attribute of another resource that does not exist yet, or when a circular dependency exists. Troubleshooting steps:
1. Read the error message — it usually names the resource and attribute
2. Check if the referenced resource is created first (add depends_on if needed)
3. Check for circular dependencies: A depends on B, B depends on A
4. Use `terraform graph | dot -Tsvg > graph.svg` to visualize the dependency graph
5. Use `terraform plan -target=resource` to isolate and apply specific resources

**Real-Time Example:**
Error: `The "for_each" value depends on resource attributes that cannot be determined until apply`
This means a for_each is using a dynamic value computed at apply time.
Fix: Use `-target` to create the dependency first, then run apply again for remaining resources.

Circular dependency:
```
resource "A" depends on resource "B"
resource "B" depends on resource "A"
```
Fix: Refactor to remove the cycle — introduce a separate shared resource, or restructure the dependency.

**Key Points to Remember:**
- `terraform graph`: visualizes dependency graph — helps find cycles
- `-target`: apply specific resource first to unblock others
- Circular dependencies: refactor resources, cannot be worked around with depends_on
- `terraform validate`: checks syntax and basic logic errors
- `TF_LOG=DEBUG terraform plan`: verbose output for deep debugging
- "known after apply" values cannot be used in for_each/count

**Best Interview Line:**
"Most Terraform dependency errors are caught at plan time, not apply time — that is exactly why I always run plan first and review it carefully before touching production."

**Common Follow-Up Questions:**
- What is a circular dependency in Terraform? → Resource A depends on B which depends on A — impossible to resolve in current form
- How do you apply resources in order? → Terraform handles order automatically; use depends_on for implicit deps
- What is `-target` flag? → Apply only a specific resource — useful for unblocking or testing

---

### Q70. How do you review Terraform changes before production apply?

**Simple Interview Answer:**
My review process:
1. Developer creates PR with Terraform changes
2. CI pipeline runs `terraform fmt`, `terraform validate`, `tflint`, `checkov` (security scan)
3. CI runs `terraform plan` and posts the plan output as a PR comment
4. Team reviews the plan — specifically looking for any `-` (destructions) or unexpected changes
5. `terraform plan -out=prod.tfplan` saves the plan
6. After PR approval, only the saved plan is applied (not a new plan): `terraform apply prod.tfplan`
7. CI/CD runs `terraform apply` only after explicit approval in the pipeline

**Real-Time Example:**
GitLab CI pipeline for Terraform:
```yaml
plan:
  stage: plan
  script:
    - terraform init
    - terraform plan -out=prod.tfplan 2>&1 | tee plan.txt
  artifacts: [plan.txt, prod.tfplan]

apply:
  stage: apply
  when: manual  # requires click approval
  script:
    - terraform apply prod.tfplan
```
Team sees plan output in CI artifacts → reviews destructions → clicks approve → apply runs.

**Key Points to Remember:**
- `terraform plan -out=plan.tfplan` saves exact plan
- `terraform apply plan.tfplan` applies saved plan (no re-plan)
- Separation: plan can be done by any engineer; apply requires approval
- Checkov/tflint/tfsec: catch security and best practice violations early
- Destructions need extra scrutiny — add comments explaining why
- Infracost: add cost estimate to PR (shows cost impact of changes)

**Best Interview Line:**
"In production, no Terraform apply runs without a reviewed plan output — the plan is the last checkpoint between a code change and a real infrastructure change."

**Common Follow-Up Questions:**
- What is Infracost? → Terraform plugin that shows monthly cost estimate for planned changes in PR
- What is tfsec? → Static analysis tool for Terraform to find security misconfigurations
- What is Atlantis? → Self-hosted Terraform PR automation tool — plan/apply via PR comments

---

## SECTION 6: CI/CD QUESTIONS

---

### Q71. What is CI/CD?

**Simple Interview Answer:**
- **CI (Continuous Integration):** Automatically build, test, and validate code every time a developer pushes a commit. Catches bugs early — before they reach production.
- **CD (Continuous Delivery):** Automatically deploy validated code to staging/production environments. Delivery = ready to deploy with a button click. Deployment = fully automatic deploy to production.

Together, CI/CD is the automated pipeline that takes code from a developer's commit to a running application in production, reliably and repeatedly.

**Real-Time Example:**
```
Developer pushes code to feature branch
    ↓
CI Pipeline triggers:
  - Lint & unit tests (2 min)
  - Build Docker image (3 min)
  - Security scan with Trivy (1 min)
  - Push to ECR with Git SHA tag
  - Deploy to dev namespace automatically
    ↓
PR merged to main branch
  - Deploy to staging automatically
  - Integration tests run
    ↓
Manual approval click
  - Deploy to production (zero downtime rolling update)
```

**Key Points to Remember:**
- CI: every push triggers build + test + scan
- CD: automated deployment to non-prod; manual gate for prod
- Fast feedback: detect failures in minutes, not days
- Consistent builds: no "works on my machine" — same pipeline every time
- Rollback: pipeline includes rollback mechanism
- Security: scans in pipeline, not an afterthought

**Best Interview Line:**
"CI/CD is the assembly line of software delivery — it replaces manual, error-prone releases with a consistent, automated process that deploys code safely, quickly, and repeatedly."

**Common Follow-Up Questions:**
- Difference between CD (Delivery) and CD (Deployment)? → Delivery: ready for prod with manual trigger; Deployment: fully automated to prod
- What is a deployment gate? → Manual approval, automated test, or quality check before next stage
- What is GitOps vs CI/CD? → GitOps uses Git as source of truth + pull-based deployment; CI/CD is push-based

---

### Q72. Explain your current deployment pipeline.

**Simple Interview Answer:**
My current pipeline (GitLab CI / GitHub Actions) has these stages:
1. **Validate:** Lint, unit tests, code quality check (SonarQube)
2. **Build:** Docker image built, tagged with Git SHA
3. **Scan:** Trivy image scan for CVEs, Checkov for IaC scan
4. **Publish:** Push image to ECR
5. **Deploy Dev:** Auto-deploy to dev namespace via Helm/ArgoCD
6. **Deploy Staging:** Auto-deploy to staging after dev tests pass
7. **Approval Gate:** Manual approval required for production
8. **Deploy Prod:** Zero-downtime rolling deploy to production
9. **Post-deploy:** Smoke tests, Grafana dashboard check

**Real-Time Example:**
```yaml
# GitLab CI stages
stages: [validate, build, scan, publish, deploy-dev, deploy-staging, deploy-prod]

build:
  script:
    - docker build -t ${ECR_URL}/${SERVICE}:${CI_COMMIT_SHA} .
    - docker push ${ECR_URL}/${SERVICE}:${CI_COMMIT_SHA}

deploy-prod:
  when: manual  # approval gate
  script:
    - helm upgrade --install ${SERVICE} ./chart
      --set image.tag=${CI_COMMIT_SHA}
      -f values.prod.yaml
      --atomic --timeout 5m
```

**Key Points to Remember:**
- Always tag images with Git SHA — never use `latest` in production
- Security scan in pipeline — fail build on CRITICAL CVEs
- Idempotent deployment: `helm upgrade --install` — works for both install and update
- `--atomic`: auto-rollback on failure
- Smoke tests after deployment verify functionality
- Notifications: Slack on success/failure

**Best Interview Line:**
"My pipeline follows the principle of 'shift left' — security scans, tests, and quality checks happen as early as possible so we catch issues when they are cheapest to fix."

**Common Follow-Up Questions:**
- How long does your pipeline take? → Typically 8-12 minutes from commit to dev deployment
- How do you handle flaky tests? → Mark as known-flaky, retry mechanism, fix root cause in sprint
- What happens if prod deploy fails? → `--atomic` rolls back, alert fires, team investigates

---

### Q73. Difference between Jenkins, GitHub Actions, GitLab CI, and CodePipeline.

**Simple Interview Answer:**
- **Jenkins:** Open-source, self-hosted, extremely flexible, huge plugin ecosystem. High operational overhead — you maintain the Jenkins server and agents. Best for complex, customized pipelines in organizations with existing Jenkins expertise.
- **GitHub Actions:** Cloud-hosted, YAML-based, integrated with GitHub repos. Easy setup, generous free tier, marketplace with thousands of actions. Best when your code is on GitHub.
- **GitLab CI:** Built into GitLab, powerful, YAML-based, excellent for monorepos. Best when code is on GitLab — no integration needed.
- **AWS CodePipeline:** AWS-native CI/CD, integrates deeply with CodeCommit, CodeBuild, ECS, EKS, CloudFormation. Best for AWS-only workflows without external CI/CD tools.

**Real-Time Example:**
- Open-source team: GitHub Actions (free, easy, community actions)
- Large enterprise with GitLab repos: GitLab CI (built-in, no extra cost)
- Organization with existing Jenkins infrastructure: Jenkins (migration cost is high)
- All-AWS shop: CodePipeline + CodeBuild (tight AWS integration, IAM-native)

**Key Points to Remember:**
- Jenkins: most flexible, most maintenance overhead
- GitHub Actions: easiest for GitHub repos, `on: push/PR` triggers
- GitLab CI: `.gitlab-ci.yml`, runners concept, excellent caching
- CodePipeline: AWS-native, pay per pipeline execution, no server maintenance
- All support parallel stages, artifacts, and environment variables
- Jenkins: Groovy pipeline scripts; others: YAML

**Best Interview Line:**
"The best CI/CD tool is the one your team already uses for source control — GitHub Actions for GitHub repos, GitLab CI for GitLab, because zero integration means faster setup and fewer failure points."

**Common Follow-Up Questions:**
- What is a GitLab Runner? → Agent that executes CI/CD jobs (like Jenkins agent)
- What is GitHub Actions marketplace? → Community-contributed reusable actions
- How do you migrate from Jenkins to GitHub Actions? → Rewrite Jenkinsfile as GitHub Actions YAML workflow

---

### Q74. How do you build and deploy Docker images?

**Simple Interview Answer:**
Build: Use `docker build` or BuildKit in CI/CD. Tag images with the Git commit SHA (never `latest` for production). Push to ECR (or other registry). Deploy: Update Helm values or Kubernetes manifest with the new image tag, and apply to the cluster.

**Real-Time Example:**
```bash
# CI/CD pipeline steps

# 1. Login to ECR
aws ecr get-login-password --region us-east-1 | \
  docker login --username AWS --password-stdin ${ECR_URL}

# 2. Build with BuildKit (faster, multi-stage support)
DOCKER_BUILDKIT=1 docker build \
  --tag ${ECR_URL}/payment-service:${GIT_SHA} \
  --tag ${ECR_URL}/payment-service:latest \
  --cache-from ${ECR_URL}/payment-service:latest \
  .

# 3. Scan before push
trivy image --exit-code 1 --severity CRITICAL ${ECR_URL}/payment-service:${GIT_SHA}

# 4. Push to ECR
docker push ${ECR_URL}/payment-service:${GIT_SHA}

# 5. Deploy to Kubernetes
helm upgrade --install payment-service ./chart \
  --set image.tag=${GIT_SHA} -f values.prod.yaml
```

**Key Points to Remember:**
- Always tag with Git SHA for traceability
- `--cache-from` reduces build time significantly
- Scan BEFORE pushing to registry (fail fast)
- Multi-stage builds reduce final image size
- ECR image scanning: enable on push in ECR settings
- Use `.dockerignore` to exclude unnecessary files from build context

**Best Interview Line:**
"Every production Docker image must be traceable to a specific Git commit — that SHA tag is what connects the running container back to the code, the test run, and the security scan."

**Common Follow-Up Questions:**
- What is BuildKit? → Next-gen Docker build engine — parallel stages, better caching, secrets handling
- How do you handle ECR authentication in CI? → IAM role for CI runner with `ecr:GetAuthorizationToken` permission
- What is a multi-stage build? → Multiple FROM statements — build in one stage, copy only artifacts to final small image

---

### Q75. How do you deploy to Kubernetes from CI/CD?

**Simple Interview Answer:**
Two approaches:
1. **Push-based (direct):** CI/CD pipeline has kubectl/helm access to cluster, runs `helm upgrade` or `kubectl apply` directly. Simple but requires cluster credentials in CI/CD.
2. **Pull-based (GitOps):** CI/CD pipeline updates the image tag in Git (values file or Kustomize). ArgoCD/FluxCD detects the change and deploys to cluster. Cluster credentials never leave the cluster.

**Real-Time Example:**
GitOps approach (preferred):
```yaml
# CI/CD pipeline step (GitLab CI)
update-image-tag:
  script:
    # Update values.prod.yaml with new image tag
    - sed -i "s/tag:.*/tag: ${CI_COMMIT_SHA}/" helmcharts/values.prod.yaml
    - git commit -am "Update payment-service image to ${CI_COMMIT_SHA}"
    - git push
# ArgoCD detects Git change → syncs Helm chart to cluster automatically
```

Direct approach:
```bash
# Pipeline has kubeconfig with limited permissions
helm upgrade --install payment-service ./chart \
  --set image.tag=${GIT_SHA} \
  --kubeconfig /tmp/kubeconfig
```

**Key Points to Remember:**
- GitOps preferred: no cluster credentials in CI/CD
- For direct: use short-lived IRSA/OIDC tokens, not static kubeconfig
- `helm upgrade --install --atomic`: idempotent + auto-rollback
- Always specify namespace explicitly
- Post-deploy: run smoke tests to verify
- Use GitHub OIDC for AWS auth (no long-lived credentials)

**Best Interview Line:**
"I prefer GitOps over push-based deployment — cluster credentials never leave the cluster, every deployment is a Git commit, and rollback is as simple as reverting a commit."

**Common Follow-Up Questions:**
- How do you get kubeconfig in GitHub Actions? → AWS OIDC + `aws eks update-kubeconfig` with IAM role
- What is the risk of push-based deployment? → Cluster credentials exposed in CI/CD environment
- What is image updater in ArgoCD? → Argocd-image-updater: automatically updates image tag in Git when new image pushed to registry

---

### Q76. How do you manage environment-specific deployments?

**Simple Interview Answer:**
I use branch-based or tag-based triggers to separate environment deployments. Dev deploys from main branch automatically. Staging deploys on manual trigger or specific tag pattern. Production deploys only from release tags with explicit approval. Each environment has its own values file, namespace, and optionally its own cluster.

**Real-Time Example:**
```yaml
# GitHub Actions workflow
on:
  push:
    branches: [main]        # triggers dev deploy
  workflow_dispatch:
    inputs:
      environment:
        type: choice
        options: [staging, production]

jobs:
  deploy-dev:
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - helm upgrade --install ... -f values.dev.yaml

  deploy-prod:
    if: github.event_name == 'workflow_dispatch' && github.event.inputs.environment == 'production'
    environment: production  # requires approval in GitHub
    steps:
      - helm upgrade --install ... -f values.prod.yaml
```

**Key Points to Remember:**
- Dev: auto-deploy on every commit
- Staging: auto-deploy from main after tests pass
- Production: manual approval gate, release tag
- Environment protection rules in GitHub/GitLab
- Different AWS accounts per environment (strongest isolation)
- Pipeline secrets scoped to environments (dev secrets != prod secrets)

**Best Interview Line:**
"Each environment has its own deployment trigger, its own values, and its own approval requirements — this way dev moves fast while production stays safe."

**Common Follow-Up Questions:**
- Do you use separate AWS accounts per environment? → Yes, ideally — separate accounts = no blast radius between envs
- How do you test hotfixes? → Hotfix branch → fast-track pipeline → direct to staging + production
- What is environment protection in GitHub? → Required reviewers and deployment branches per environment

---

### Q77. How do you handle failed deployment?

**Simple Interview Answer:**
If deployment fails: 1) The pipeline fails with an error and notifications are sent (Slack/email). 2) If using `--atomic` in Helm, it auto-rolls back. 3) If not, manually rollback with `helm rollback` or `kubectl rollout undo`. 4) Investigate root cause using pod logs and events. 5) Fix the issue and re-deploy. 6) Add a test case or gate to prevent the same failure in future.

**Real-Time Example:**
```
Production deploy fails → Slack alert fires:
"❌ Deployment payment-service v2.1 FAILED in production"

Steps:
1. Check pipeline logs → Helm upgrade failed: pods not ready in 5 minutes
2. kubectl describe pod → ImagePullBackOff: ECR image tag not found
3. Root cause: CI pushed wrong image tag (v2.1 but values said v2.0)
4. Immediate: helm rollback payment-service (auto-done by --atomic)
5. Fix: update CI to verify image exists in ECR before deploying
6. Re-deploy with correct fix
```

**Key Points to Remember:**
- `--atomic` in Helm: auto-rollback on timeout
- `kubectl rollout undo`: rollback K8s deployment
- Always have rollback as a documented runbook step
- Notifications must fire immediately on failure
- Root cause analysis after rollback — not before
- Post-deploy smoke tests catch functional failures (not just pod startup)

**Best Interview Line:**
"My pipeline is designed to fail safe — if anything goes wrong during deployment, it automatically rolls back and alerts the team before any customer is affected."

**Common Follow-Up Questions:**
- How long before you decide to rollback? → Defined timeout (5-10 min) + error rate threshold in Grafana
- Who decides to rollback? → On-call engineer, but it can be automated with --atomic
- How do you handle database migrations on rollback? → Backward-compatible migrations only; rollback app code, not DB schema

---

### Q78. How do you implement rollback in pipeline?

**Simple Interview Answer:**
Rollback can be: 1) **Automatic** — Helm `--atomic` flag auto-rolls back if pods don't start in timeout. 2) **Manual pipeline trigger** — a separate CI/CD job `rollback-production` that runs `helm rollback` to the previous revision. 3) **GitOps rollback** — revert the Git commit that changed the image tag → ArgoCD auto-syncs back to previous version.

**Real-Time Example:**
GitLab CI rollback job:
```yaml
rollback-prod:
  stage: rollback
  when: manual  # triggered manually from pipeline UI
  script:
    - helm rollback ${SERVICE_NAME} -n production
    - kubectl rollout status deployment/${SERVICE_NAME} -n production
  environment:
    name: production
```

GitOps rollback:
```bash
# Revert the image tag commit in Git
git revert HEAD
git push
# ArgoCD detects revert → re-syncs old image tag → zero-downtime rollback
```

**Key Points to Remember:**
- Helm: `helm rollback release-name [revision]`
- kubectl: `kubectl rollout undo deployment/name`
- GitOps: git revert → ArgoCD handles deployment
- Document rollback steps in runbook
- Test rollback in staging before you need it in prod
- Rollback does NOT fix database migration issues — plan for forward-only migrations

**Best Interview Line:**
"Rollback is not an emergency procedure — it is a planned, tested capability that should be executable in under 5 minutes by any on-call engineer at 3 AM."

**Common Follow-Up Questions:**
- How do you rollback a Terraform change? → Revert .tf file in Git → plan + apply
- Can you rollback a failed DB migration? → Only if using reversible migrations or point-in-time restore
- How do you rollback in blue-green? → Switch traffic back to blue environment

---

### Q79. How do you add security scanning in CI/CD?

**Simple Interview Answer:**
I integrate security scanning at multiple stages of the pipeline:
1. **SAST (Static Application Security Testing):** SonarQube, Semgrep — scans source code for vulnerabilities
2. **Dependency scanning:** `npm audit`, `pip-audit`, OWASP Dependency-Check — finds vulnerable libraries
3. **Container image scanning:** Trivy, Snyk, ECR scanning — scans Docker image layers for CVEs
4. **IaC scanning:** Checkov, tfsec — scans Terraform/Helm for security misconfigurations
5. **Secret detection:** GitLeaks, git-secrets — prevents secrets from being committed

**Real-Time Example:**
```yaml
# GitHub Actions security pipeline
security-scan:
  steps:
    # 1. Secret detection
    - uses: gitleaks/gitleaks-action@v2
    
    # 2. SAST
    - run: semgrep --config=auto --error
    
    # 3. Dependency scan
    - run: trivy fs --scanners vuln .
    
    # 4. Docker image scan
    - run: trivy image --exit-code 1 --severity CRITICAL myapp:${SHA}
    
    # 5. IaC scan
    - run: checkov -d terraform/ --check CKV_AWS_*
```
Fail the pipeline if CRITICAL severity issues found — block merge to main.

**Key Points to Remember:**
- Shift security left — scan in PR, not after deployment
- Block on CRITICAL, warn on HIGH, report on MEDIUM
- False positives: create suppression files with justification
- ECR push scanning: additional layer of protection
- Runtime scanning: Falco or Sysdig for production anomaly detection
- Track and remediate findings with CVE management process

**Best Interview Line:**
"Security scanning in CI/CD is non-negotiable — a CRITICAL CVE found in a PR costs 30 minutes to fix; the same CVE found in production can cost millions and your job."

**Common Follow-Up Questions:**
- What is Trivy? → Open-source vulnerability scanner for containers, filesystems, and IaC
- How do you handle false positives in scanning? → `.trivyignore` or Checkov suppress comments with justification
- What is DAST? → Dynamic Application Security Testing — tests running application for vulnerabilities

---

### Q80. How do you manage pipeline secrets?

**Simple Interview Answer:**
Pipeline secrets (AWS credentials, Docker passwords, API keys) must never be in code or pipeline YAML. I use: 1) **Native CI/CD secrets** — GitHub Secrets, GitLab CI Variables, Jenkins Credentials — encrypted at rest, masked in logs. 2) **AWS OIDC** — GitHub/GitLab assumes an IAM role via OIDC federation — no long-lived AWS keys at all. 3) **Vault** — enterprise secret management, short-lived dynamic credentials.

**Real-Time Example:**
GitHub Actions with OIDC (no long-lived AWS keys):
```yaml
permissions:
  id-token: write
  contents: read

steps:
  - name: Configure AWS via OIDC
    uses: aws-actions/configure-aws-credentials@v4
    with:
      role-to-assume: arn:aws:iam::123456789:role/github-actions-role
      aws-region: us-east-1
  # Now AWS CLI/Terraform work with temporary credentials
```
No AWS_ACCESS_KEY_ID or AWS_SECRET_ACCESS_KEY stored anywhere. IAM role has only the permissions the pipeline needs.

**Key Points to Remember:**
- OIDC is the gold standard — temporary credentials, no storage of long-term keys
- GitHub Secrets / GitLab Variables: encrypted, masked in output, scoped to env
- Never log secrets — `set +x` in shell, or use masking
- Rotate secrets regularly — automate rotation
- Audit secret usage — who accessed what when
- Separate secrets per environment (dev pipeline cannot access prod secrets)

**Best Interview Line:**
"The most secure CI/CD pipeline is one where no long-lived credentials exist anywhere — OIDC federation means the pipeline gets temporary AWS credentials that expire in minutes."

**Common Follow-Up Questions:**
- What is OIDC federation? → Allows CI/CD to assume an IAM role using a JWT token — no static keys
- How do you rotate secrets in CI/CD? → Automate rotation in Secrets Manager, update CI/CD secret reference
- What if a pipeline secret is exposed? → Immediately rotate/revoke, audit access logs, investigate exposure

---

### Q81. What is blue-green deployment?

**Simple Interview Answer:**
Blue-green deployment maintains two identical production environments — Blue (current live) and Green (new version). Traffic goes entirely to Blue. You deploy the new version to Green, test it, then switch all traffic from Blue to Green. If Green has issues, you instantly switch back to Blue. There is zero downtime during the switch.

**Real-Time Example:**
On AWS:
- Blue: EKS namespace `prod-blue` with v1.0 of app, ALB target group → prod-blue pods
- Green: EKS namespace `prod-green` with v2.0 of app
- Test v2.0 in prod-green (with real prod database, but separate traffic)
- Switch ALB listener rule to point to prod-green target group
- Monitor for 15 minutes → if stable, decommission prod-blue
- If issue → switch listener rule back to prod-blue (< 1 minute rollback)

**Key Points to Remember:**
- Two full environments running simultaneously
- Instant switch (Route 53 weighted routing or ALB rule change)
- Zero downtime deployment and zero-downtime rollback
- Cost: 2x resource cost during transition
- Database must be compatible with both versions during switch
- Better than canary when full instant switch is needed

**Best Interview Line:**
"Blue-green is the gold standard for zero-downtime deployment when you need instant rollback capability — the cost of running two environments simultaneously is worth the ability to roll back in under 60 seconds."

**Common Follow-Up Questions:**
- How is blue-green different from canary? → Blue-green = full switch at once; canary = gradual traffic shift
- How do you handle database migrations with blue-green? → Schema must be backward compatible (additive only)
- What is the cost concern with blue-green? → Running two full environments = 2x cost during transition window

---

### Q82. What is canary deployment?

**Simple Interview Answer:**
Canary deployment gradually shifts a small percentage of traffic to the new version while the majority still hits the old version. Start with 5-10% → monitor → if metrics are healthy, increase to 25%, 50%, 100%. If issues are detected in the canary group, roll it back — only a small % of users were affected.

**Real-Time Example:**
On EKS with AWS ALB:
```
v1.0 pods: 9 replicas (90% traffic)
v2.0 pods: 1 replica (10% traffic)
ALB weighted target groups: 90% → v1.0, 10% → v2.0

# Monitor for 30 minutes:
# - Error rate similar for both groups? ✓
# - Latency similar? ✓
# - No alerts? ✓
# Increase to 50/50, then 100% v2.0
```
With Argo Rollouts: fully automated canary with analysis based on Prometheus metrics. Auto-rollback if error rate exceeds threshold.

**Key Points to Remember:**
- Small % of real traffic to new version
- Metrics-driven: promote or rollback based on real data
- Lower risk than full deployment, but slower
- Argo Rollouts: K8s-native canary with automated analysis
- Istio: traffic splitting at service mesh level
- Good for: high-risk features, performance-sensitive changes

**Best Interview Line:**
"Canary deployment lets real production traffic be your final quality gate — if 5% of users experience issues, you catch it before it hits 100% and roll back with minimal blast radius."

**Common Follow-Up Questions:**
- What is Argo Rollouts? → Kubernetes controller for canary and blue-green deployments with analysis
- How do you define success criteria for canary? → Error rate < 1%, p99 latency < 200ms, no alerts firing
- What is a sticky canary? → Same users always go to canary for consistent testing experience (session-based)

---

### Q83. How do you avoid downtime during deployment?

**Simple Interview Answer:**
Key strategies: 1) **Rolling updates** with `maxUnavailable: 0` — replace pods one at a time, no downtime. 2) **Readiness probes** — pod only receives traffic when fully ready. 3) **PodDisruptionBudget (PDB)** — ensures minimum number of pods stay running during updates. 4) **Graceful shutdown** — app handles SIGTERM, finishes in-flight requests before stopping. 5) **Pre-stop hook** — adds delay before pod stops to drain connections.

**Real-Time Example:**
```yaml
# Deployment strategy
strategy:
  rollingUpdate:
    maxUnavailable: 0  # no pod removed until replacement is ready
    maxSurge: 1        # one extra pod created during update

# Readiness probe - pod gets traffic only when /health returns 200
readinessProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 5

# Graceful shutdown
lifecycle:
  preStop:
    exec:
      command: ["sleep", "5"]  # allow ALB to drain connections
terminationGracePeriodSeconds: 30
```

**Key Points to Remember:**
- maxUnavailable: 0 is most important for zero-downtime
- Readiness probe: determines when pod is truly ready for traffic
- terminationGracePeriodSeconds: time for in-flight requests to complete
- preStop hook: waits for ALB to de-register pod before shutting down
- PodDisruptionBudget: `minAvailable: 2` ensures at least 2 pods always run
- Connection draining: ALB deregistration delay (default 300s, reduce to 30s for faster deploys)

**Best Interview Line:**
"Zero-downtime deployment is a system property, not a deployment feature — it requires the right deployment strategy, proper health checks, graceful shutdown, and well-configured load balancer draining to all work together."

**Common Follow-Up Questions:**
- What is PodDisruptionBudget? → Policy that limits how many pods can be down at once during voluntary disruptions
- What is terminationGracePeriodSeconds? → Time given to pod to finish in-flight requests before being force-killed
- What happens if readiness probe never passes? → Pod stays in state `0/1 Ready` and never receives traffic — rolling update stalls

---

### Q84. How do you approve production deployment?

**Simple Interview Answer:**
Production deployments require a formal approval gate. Approaches:
1. **CI/CD manual approval:** GitHub Environments (required reviewers), GitLab protected environments, Jenkins input step — a human clicks Approve before the deploy job runs
2. **Merge-based:** Deployment triggered only by merge to a protected `production` branch, which requires PR review
3. **Change management integration:** Raise a change ticket (ServiceNow, Jira), get CAB approval for scheduled maintenance windows (common in fintech/banking)

**Real-Time Example:**
GitHub Actions with environment protection:
```yaml
deploy-prod:
  environment:
    name: production  # configured with required reviewers in GitHub settings
  steps:
    - run: helm upgrade --install ... -f values.prod.yaml
```
When this job starts, GitHub sends notification to required reviewers (e.g., team lead + security engineer). One of them reviews the plan and clicks Approve. Only then does the deployment job execute.

**Key Points to Remember:**
- At least 2 approvers for critical production changes
- Approver must be different from deployer (4-eyes principle)
- Review the terraform plan / deployment diff before approving
- Time-bound approvals: approval expires after 24 hours
- Emergency deployments: documented exception process
- Fintech: change management board (CAB) approval often required

**Best Interview Line:**
"Production approval is not a bureaucratic checkbox — it is the final human review of what is about to change in a system that real users depend on, and it should always have a second set of eyes."

**Common Follow-Up Questions:**
- How do you handle emergency hotfix approvals? → Pre-agreed emergency change process, single approver, post-deploy review
- What is a deployment freeze? → Period (e.g., year-end) when no prod deployments allowed except critical fixes
- Who can approve production? → Senior engineers, tech lead, or security review for security changes

---

### Q85. How do you handle database migration in CI/CD?

**Simple Interview Answer:**
Database migrations must be carefully handled to avoid downtime. Best practice: **backward-compatible, additive-only migrations** — never drop or rename columns in the same deploy as the code change that stops using them. Use a migration tool (Flyway, Liquibase, Alembic) that tracks which migrations have run. Run migrations before deploying new app code, ideally as a Kubernetes Job before the Helm upgrade.

**Real-Time Example:**
```yaml
# Kubernetes Job runs migration before app deployment
# In Helm chart, pre-upgrade hook:
annotations:
  "helm.sh/hook": pre-upgrade
  "helm.sh/hook-weight": "-1"

# The job:
containers:
- name: db-migrate
  image: payment-service:${TAG}
  command: ["python", "manage.py", "migrate"]
  env:
  - name: DB_URL
    valueFrom:
      secretKeyRef: {name: db-secret, key: url}
```

Safe migration sequence for renaming a column:
1. Deploy: Add new column (backward compatible — old code still works)
2. Deploy: New code writes to both old and new column
3. Deploy: New code reads only from new column
4. Deploy: Remove old column (old code no longer running)

**Key Points to Remember:**
- Never do destructive schema changes in same deploy as code change
- Migrations run before app code (Helm pre-upgrade hook or init container)
- Keep migrations idempotent (can run multiple times safely)
- Test migrations on staging with production data copy before prod
- Rollback: you can rollback app code, but rolling back DB schema is risky — plan for forward-only
- Backup: take RDS snapshot before any schema migration

**Best Interview Line:**
"Database migrations and code deployments must be decoupled — a migration that cannot be rolled back safely means the code change also cannot be safely rolled back."

**Common Follow-Up Questions:**
- What is Flyway? → SQL migration tool that tracks and runs versioned migration scripts
- What is an expand-contract pattern? → Same as additive migration: expand (add new), then contract (remove old) over two deploys
- How do you test migrations? → Run on a staging DB restored from a recent prod backup

---

## SECTION 7: GITOPS / ARGOCD / FLUX QUESTIONS

---

### Q86. What is GitOps?

**Simple Interview Answer:**
GitOps is a deployment methodology where Git is the single source of truth for the desired state of infrastructure and applications. Instead of CI/CD pushing changes to the cluster, a GitOps operator (ArgoCD, FluxCD) running inside the cluster continuously monitors a Git repo and pulls changes to make the cluster match the Git state. Any manual change to the cluster that does not exist in Git is detected as drift and can be automatically reverted.

**Real-Time Example:**
```
Developer pushes code → CI/CD builds image, pushes to ECR
CI/CD updates image tag in values.yaml in Git (via PR or direct commit)
ArgoCD detects Git change → compares with cluster state
ArgoCD applies new Helm chart with updated image tag → rolling update
If someone runs `kubectl scale deployment api --replicas=5` manually:
ArgoCD detects drift → reverts to 3 replicas (as defined in Git)
```

**Key Points to Remember:**
- Git = source of truth, not CI/CD runner
- Pull-based: cluster pulls from Git (not CI pushing to cluster)
- Declarative: you describe the desired state in Git
- Automated drift detection and correction
- Full audit trail: all changes are Git commits
- Rollback = git revert (no special skills needed)

**Best Interview Line:**
"GitOps is not just a deployment tool — it is a governance model where every production state is a Git commit, fully auditable, peer-reviewed, and instantly revertable."

**Common Follow-Up Questions:**
- What is drift in GitOps? → Cluster state differs from what is defined in Git
- Can GitOps replace CI? → No — CI still builds and tests code; GitOps handles deployment
- What is the GitOps operator pattern? → An agent inside the cluster watches Git and reconciles state

---

### Q87. How is GitOps different from normal CI/CD?

**Simple Interview Answer:**
- **Normal CI/CD (Push-based):** CI/CD pipeline has direct access to the cluster. After building, it pushes the deployment by running kubectl/helm commands. Cluster credentials are in the CI/CD system.
- **GitOps (Pull-based):** CI/CD only updates Git (image tag, values). The GitOps operator inside the cluster polls Git and pulls changes into the cluster. No cluster credentials in CI/CD.

**Real-Time Example:**
Push-based (normal CI/CD):
```
CI/CD pipeline → kubectl apply / helm upgrade → K8s API server
(CI/CD has cluster access = security risk)
```

Pull-based (GitOps):
```
CI/CD pipeline → git commit (update image tag)
ArgoCD (inside cluster) → git pull → detects change → helm upgrade
(Cluster credentials never leave the cluster)
```

**Key Points to Remember:**
- Push: CI/CD writes to cluster; Pull: cluster reads from Git
- GitOps: more secure (no cluster creds in CI/CD)
- GitOps: full audit trail in Git history
- Push-based: simpler setup, widely used
- GitOps: better for large teams, compliance requirements
- Both can coexist: CI pushes to registry and Git; ArgoCD pulls and deploys

**Best Interview Line:**
"GitOps inverts the security model — instead of CI/CD pushing into the cluster with cluster-admin credentials, the cluster pulls its desired state from Git where access control and audit already exist."

**Common Follow-Up Questions:**
- What is the operator pattern? → Software running inside cluster that watches resources and reconciles them
- Is GitOps suitable for all teams? → Better for large teams; push-based can be simpler for small teams
- Can you use GitOps for Terraform? → Atlantis and Terraform Cloud follow a similar pattern for IaC

---

### Q88. What is ArgoCD?

**Simple Interview Answer:**
ArgoCD is a declarative GitOps continuous delivery tool for Kubernetes. It runs inside the Kubernetes cluster and continuously monitors a Git repository. When it detects that the Git state and cluster state differ, it can automatically or manually synchronize them. ArgoCD provides a web UI to visualize all applications, their sync status, and deployment history.

**Real-Time Example:**
```
ArgoCD Application definition:
  Git repo: https://github.com/company/k8s-configs
  Path: production/payment-service
  Target: EKS cluster, namespace: production
  Sync policy: automatic

Workflow:
1. CI/CD updates image tag in Git
2. ArgoCD detects OutOfSync (Git differs from cluster)
3. ArgoCD pulls Helm chart, renders with new values
4. Applies to cluster via K8s API
5. Shows "Synced" green status in UI
6. Deployment history shows: who changed what, when, what Git SHA
```

**Key Points to Remember:**
- ArgoCD = GitOps CD tool for Kubernetes
- Runs as controller + API server + UI inside the cluster
- Application CRD: defines source (Git) and destination (cluster/namespace)
- Auto-sync: automatically applies Git changes to cluster
- Manual sync: you review and click Sync in UI
- Multi-cluster: one ArgoCD can manage multiple clusters

**Best Interview Line:**
"ArgoCD gave us something we never had with push-based CI/CD — a real-time view of what is actually running in the cluster versus what should be running, with one-click sync to fix any drift."

**Common Follow-Up Questions:**
- How does ArgoCD authenticate to multiple clusters? → Cluster secrets stored in ArgoCD namespace
- What is ArgoCD ApplicationSet? → Template to create multiple Applications from a single definition
- What is ArgoCD Notifications? → Sends Slack/email when sync status changes

---

### Q89. How does ArgoCD sync Kubernetes manifests?

**Simple Interview Answer:**
ArgoCD syncs by comparing the desired state in Git with the actual state in the cluster. It calculates a diff and applies only the resources that are different. The sync process:
1. Pull latest Git commit from the configured repo/path/branch
2. Render manifests (raw YAML, Helm, Kustomize)
3. Compare rendered manifests with live Kubernetes resources
4. Apply diff via Kubernetes API (kubectl apply equivalent)
5. Report sync status: Synced, OutOfSync, or error

**Real-Time Example:**
```
Git has Deployment with replicas: 3
Cluster has Deployment with replicas: 2 (someone ran kubectl scale manually)

ArgoCD detects: OutOfSync
If auto-sync: ArgoCD applies kubectl patch to set replicas: 3
If manual sync: UI shows diff, user clicks Sync
After sync: status changes to Synced (green)
```

Sync operations → stored in ArgoCD history → can roll back to any previous sync.

**Key Points to Remember:**
- ArgoCD uses server-side apply (kubectl apply --server-side)
- Diff is shown in UI before sync (line-by-line diff)
- Pruning: delete resources that exist in cluster but not in Git (must enable explicitly)
- Self-heal: if cluster drifts, ArgoCD re-applies Git state
- Sync waves: control order of resource application
- Resource hooks: pre/post sync jobs (like Helm hooks)

**Best Interview Line:**
"ArgoCD sync is not just deployment — it is continuous reconciliation. The cluster is always being checked against Git, and any drift is either automatically corrected or immediately visible."

**Common Follow-Up Questions:**
- What is resource pruning in ArgoCD? → Deletes cluster resources that no longer exist in Git (must opt-in)
- What is self-heal? → ArgoCD automatically re-syncs if cluster state drifts from Git
- What is a sync wave? → Order of resource application during sync (e.g., CRDs before CRs)

---

### Q90. What is the difference between push-based and pull-based deployment?

**Simple Interview Answer:**
- **Push-based:** CI/CD pipeline pushes changes directly to the cluster by running kubectl/helm commands. The pipeline needs cluster credentials. Simple to understand but less secure.
- **Pull-based:** An agent (ArgoCD/Flux) inside the cluster continuously polls Git for changes and pulls + applies them. The cluster credentials never leave the cluster. More secure, better audit trail, automatic drift detection.

**Real-Time Example:**
Push-based risk: Jenkins has a kubeconfig with cluster-admin rights stored as a secret. If Jenkins is compromised, attacker has full cluster access.

Pull-based security: ArgoCD runs inside the cluster. CI/CD only writes to Git. Even if CI/CD is compromised, attacker can only modify Git (which has branch protection, code review, and audit logs).

**Key Points to Remember:**
- Push: credentials in CI/CD system (risk)
- Pull: credentials inside cluster only (safer)
- Push: no drift detection — cluster can diverge
- Pull: continuous drift detection and reconciliation
- Push: direct feedback from deployment in pipeline
- Pull: deployment status tracked in GitOps tool (ArgoCD UI)

**Best Interview Line:**
"Pull-based deployment flips the trust model — instead of giving CI/CD keys to the kingdom, the cluster governs itself by watching Git, where every change has been reviewed and approved."

**Common Follow-Up Questions:**
- Can you combine push and pull? → Yes — CI pushes image to registry + updates Git; ArgoCD pulls from Git
- What is FluxCD? → Alternative GitOps operator to ArgoCD, CNCF project, more CLI-focused
- What is the risk of auto-sync? → A bad commit auto-deploys to prod — use manual sync gate for production

---

### Q91. What is ArgoCD auto-sync?

**Simple Interview Answer:**
Auto-sync is an ArgoCD feature that automatically synchronizes the cluster to match the Git state whenever it detects an OutOfSync condition. When enabled, you do not need to manually click Sync — as soon as a Git change is pushed, ArgoCD applies it to the cluster automatically within a few minutes.

**Real-Time Example:**
```yaml
# ArgoCD Application with auto-sync enabled
spec:
  syncPolicy:
    automated:
      prune: true      # delete resources removed from Git
      selfHeal: true   # re-apply if cluster drifts
    syncOptions:
      - CreateNamespace=true
```
- Dev environment: auto-sync ON — every commit auto-deploys. Fast feedback for developers.
- Production: auto-sync OFF — manual review + click Sync in ArgoCD UI. Prevents accidental prod changes.

**Key Points to Remember:**
- Auto-sync: good for dev/staging, risky for production
- prune: ON = removes cluster resources deleted from Git (be careful)
- selfHeal: ON = reverts manual cluster changes automatically
- Sync interval: ArgoCD checks Git every 3 minutes by default
- Webhook: trigger immediate sync on Git push (faster than polling)
- Disable auto-sync for prod and use manual approval process

**Best Interview Line:**
"Auto-sync is powerful for development speed but must be gated for production — the ability to automatically deploy any Git commit is only as safe as your code review and merge protection rules."

**Common Follow-Up Questions:**
- What is ArgoCD webhook? → GitHub/GitLab webhook triggers immediate sync instead of waiting for polling interval
- What is the default poll interval? → 3 minutes (configurable)
- How do you prevent auto-sync in prod? → Set `syncPolicy: {}` (no automated), require manual sync

---

### Q92. How do you rollback using ArgoCD?

**Simple Interview Answer:**
ArgoCD rollback restores the cluster to a previous sync state by redeploying the manifests from a previous Git revision. From the ArgoCD UI: Applications → select app → History → select previous sync → click Rollback. From CLI: `argocd app rollback <app-name> <revision>`. This re-applies the Kubernetes manifests from that Git commit.

**Real-Time Example:**
```bash
# CLI rollback
argocd app history payment-service
# ID  DATE                   REVISION
# 15  2024-01-15 10:00:00   main@a1b2c3d (CURRENT - BROKEN)
# 14  2024-01-14 15:00:00   main@e5f6g7h (LAST GOOD)

argocd app rollback payment-service 14
# ArgoCD re-deploys manifests from revision 14
# Kubernetes rolling update replaces broken pods
```

Note: If auto-sync is ON, ArgoCD will immediately re-sync to latest after rollback. To rollback effectively, either: 1) Revert the Git commit (proper GitOps rollback) or 2) Disable auto-sync temporarily.

**Key Points to Remember:**
- Proper GitOps rollback = `git revert` the bad commit → ArgoCD syncs old state
- ArgoCD UI rollback: quick but bypasses Git history
- Auto-sync must be OFF for ArgoCD rollback to stick
- Rollback deploys same Kubernetes manifests as before (same image tag, same config)
- Check sync status after rollback: should show Synced
- Database migrations: code rollback may not be enough if schema changed

**Best Interview Line:**
"In GitOps, the cleanest rollback is always a git revert — it restores the desired state in Git and ArgoCD naturally deploys the old version, with full audit trail showing the rollback."

**Common Follow-Up Questions:**
- How do you rollback when auto-sync is enabled? → Revert Git commit (auto-sync will deploy old version) OR temporarily disable auto-sync
- Does ArgoCD rollback update the Git history? → No, only reverting the Git commit updates history
- Can you rollback to a specific Docker image? → Update image tag in Git (revert commit or new commit)

---

### Q93. How do you manage secrets in GitOps?

**Simple Interview Answer:**
Secrets cannot be stored in plain text in Git. Three main approaches:
1. **External Secrets Operator (ESO):** Secrets stored in AWS Secrets Manager/Vault. ESO runs in cluster and syncs them to Kubernetes Secrets. Git only has the ExternalSecret resource definition (no sensitive values).
2. **Sealed Secrets (Bitnami):** Encrypt Kubernetes Secrets using a cluster-specific key. Encrypted YAML is safe to store in Git. Controller in cluster decrypts them.
3. **SOPS (Mozilla) + ArgoCD plugin:** Encrypt secret files with KMS/PGP, commit encrypted files to Git, ArgoCD plugin decrypts during sync.

**Real-Time Example:**
External Secrets Operator (most common in AWS):
```yaml
# Stored in Git (no sensitive values)
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
spec:
  secretStoreRef:
    name: aws-secretsmanager-store
  target:
    name: db-credentials
  data:
    - secretKey: password
      remoteRef:
        key: /prod/rds/password
```
Git has only references to secrets, not secret values. Actual values live in AWS Secrets Manager, encrypted with KMS.

**Key Points to Remember:**
- Never commit plain-text secrets to Git — even private repos
- ESO: secrets in AWS SM → synced to K8s Secrets (AWS-native approach)
- Sealed Secrets: cluster-specific encryption, simpler for small teams
- SOPS: file-based encryption, flexible
- Vault Agent Injector: Vault injects secrets into pods as files/env vars
- Audit: who changed the secret in Secrets Manager? CloudTrail log.

**Best Interview Line:**
"In GitOps, Git should be the source of truth for configuration, but secrets belong in a dedicated secrets manager — Git stores the reference and the access policy, never the secret itself."

**Common Follow-Up Questions:**
- What happens if Secrets Manager is down? → K8s Secret already synced — app still works; ESO retries sync
- How often does ESO sync? → Configurable interval, default every 1 hour; can be triggered by event
- What is Vault Agent Injector? → Vault sidecar that injects secrets into pod via shared volume

---

### Q94. What happens if someone manually changes a Kubernetes resource?

**Simple Interview Answer:**
In GitOps with ArgoCD, manual changes create "drift" — the cluster state differs from the Git state. ArgoCD detects this within 3 minutes (or immediately if webhook is configured) and shows the Application as "OutOfSync." If self-heal is enabled, ArgoCD automatically reverts the manual change. If self-heal is disabled, it stays OutOfSync until someone syncs it manually (which reverts the change) or updates Git to match.

**Real-Time Example:**
Someone runs: `kubectl scale deployment payment-api --replicas=10 -n production`
Git says: `replicas: 3`
ArgoCD detects: OutOfSync → shows diff in UI: cluster=10, git=3
If selfHeal=true → ArgoCD patches deployment back to replicas: 3 automatically within 3 minutes
If selfHeal=false → Alert fires "Application OutOfSync" → on-call investigates → decides to sync (revert to 3) or update Git to 10

**Key Points to Remember:**
- Manual change = drift from Git state
- ArgoCD polls every 3 minutes OR immediately via webhook
- OutOfSync = visual indicator in ArgoCD UI
- selfHeal: true → auto-revert manual changes (strong GitOps enforcement)
- Without selfHeal: manual changes persist until next sync
- Notifications: ArgoCD can alert on OutOfSync to Slack/email

**Best Interview Line:**
"GitOps makes unauthorized manual changes visible and reversible — in a compliant environment, the cluster should only reflect what is in Git, and any deviation is treated as a policy violation."

**Common Follow-Up Questions:**
- What if the manual change was an emergency fix? → Update Git to match (retroactively) and raise a PR for proper review
- Can you disable self-heal for specific resources? → Yes, using `argocd.argoproj.io/managed-by` or resource exclusions
- What is resource tracking in ArgoCD? → How ArgoCD knows which cluster resources it manages (label, annotation, or UID)

---

### Q95. How do you structure Git repositories for GitOps?

**Simple Interview Answer:**
Two common patterns:
1. **Mono-repo:** All application manifests in one Git repository, organized by environment and team.
2. **Multi-repo:** Separate repo per application/team, with a common infra/config repo for shared components.

In either case: separate application code from Kubernetes configuration. Application repos have the Dockerfile and source code. Config repos have Helm values, Kustomize overlays, and ArgoCD Application definitions.

**Real-Time Example:**
```
k8s-configs/ (GitOps config repo)
├── apps/
│   ├── production/
│   │   ├── payment-service/
│   │   │   ├── values.yaml
│   │   │   └── kustomization.yaml
│   │   └── frontend/
│   │       └── values.yaml
│   └── staging/
├── infrastructure/
│   ├── monitoring/       # prometheus, grafana
│   ├── logging/          # fluent-bit, elasticsearch
│   └── ingress/          # aws-load-balancer-controller
└── argocd/
    └── apps/             # ArgoCD Application definitions (App of Apps)
```
ArgoCD "App of Apps": one root Application that manages all other Application definitions.

**Key Points to Remember:**
- Separate app code repo from K8s config repo
- Config repo changes → ArgoCD deploys (no cluster credentials in app CI)
- Environment separation: `/production`, `/staging`, `/dev` folders
- App of Apps pattern: root ArgoCD Application manages all others
- Branch protection on config repo: PR required for production path changes
- Naming: clear, consistent conventions for easy navigation

**Best Interview Line:**
"The GitOps repo structure is your deployment architecture in code — it should be as well-organized as your application code, with clear separation between environments and clear ownership."

**Common Follow-Up Questions:**
- What is the App of Apps pattern? → Root ArgoCD Application that deploys other ArgoCD Applications
- Mono-repo vs multi-repo? → Mono-repo: simpler, single PR for cross-service changes; Multi-repo: better isolation, clearer ownership
- How do you handle ArgoCD Application definitions? → Store in Git (Apps of Apps), not manually in ArgoCD UI

---
