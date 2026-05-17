# DevOps Interview Answers — Part 3
## Sections 8–11: Docker, Monitoring, DevSecOps, Linux

---

## SECTION 8: DOCKER / CONTAINER QUESTIONS

---

### Q96. What is Docker?

**Simple Interview Answer:**
Docker is a platform for building, packaging, and running applications in containers. A container bundles the application code with all its dependencies (libraries, runtime, config) into a single portable unit. It runs consistently across any environment — developer laptop, CI/CD server, or production Kubernetes cluster. Docker solved the classic "works on my machine" problem.

**Real-Time Example:**
Without Docker: "It works on my laptop (Python 3.8, lib v1.2) but fails on the server (Python 3.6, lib v1.0)."
With Docker:
```bash
# Build the exact same environment everywhere
docker build -t payment-service:v1.0 .
docker run -p 8080:8080 payment-service:v1.0
# Same container runs on laptop, CI, staging, production
# Exact same OS, libraries, dependencies — always
```

**Key Points to Remember:**
- Container = isolated process with its own filesystem and network
- Image = immutable snapshot of the container (template)
- Docker Hub / ECR = registry to store and share images
- Much lighter than VMs (shares host OS kernel)
- Dockerfile: instructions to build the image
- `docker build`, `docker run`, `docker push/pull` — basic workflow

**Best Interview Line:**
"Docker eliminated the environment inconsistency problem — what you build in CI is exactly what runs in production, byte for byte."

**Common Follow-Up Questions:**
- Difference between Docker and a VM? → VM: full OS per instance; Container: shares host kernel, lighter, faster startup
- What is docker-compose? → Tool to run multi-container apps locally (dev/test), not for production
- What is container registry? → Storage for Docker images — ECR (AWS), GCR (GCP), Docker Hub

---

### Q97. Difference between image and container.

**Simple Interview Answer:**
- **Image:** Read-only template used to create containers. It is built from a Dockerfile and stored in a registry. Think of it as a blueprint or class definition. Immutable — never changes once built.
- **Container:** A running instance of an image. It is a live process with its own isolated filesystem, network, and process space. Multiple containers can run from the same image. Think of it as an object instantiated from a class.

**Real-Time Example:**
```bash
# Image: built once, stored in ECR, used many times
docker build -t payment-service:v1.0 .
docker push ecr.aws/payment-service:v1.0

# Container: running instance of the image
docker run -d -p 8080:8080 payment-service:v1.0
docker run -d -p 8081:8080 payment-service:v1.0  # second container, same image
docker run -d -p 8082:8080 payment-service:v1.0  # third container, same image

# Three containers, one image
docker ps  # shows all three running
```

**Key Points to Remember:**
- Image: immutable, stored in registry, shareable
- Container: mutable runtime, created from image, ephemeral
- One image → many containers (scalability)
- Container filesystem: writable layer on top of read-only image layers
- Container stops → data in its filesystem is lost (use volumes for persistence)
- `docker images` lists images; `docker ps` lists containers

**Best Interview Line:**
"The image is the recipe; the container is the dish — you bake the recipe once and can make infinite dishes from it, each isolated and independent."

**Common Follow-Up Questions:**
- Can you modify an image? → No, but you can create a new image based on it (FROM existing-image in Dockerfile)
- What happens to data when a container stops? → Lost unless mounted to a volume or host path
- What is a dangling image? → Untagged image layer not referenced by any image — clean with `docker image prune`

---

### Q98. Explain Dockerfile.

**Simple Interview Answer:**
A Dockerfile is a text file containing step-by-step instructions to build a Docker image. Each instruction creates a new layer in the image. Common instructions: `FROM` (base image), `RUN` (execute command), `COPY` (copy files), `ENV` (environment variable), `EXPOSE` (document port), `CMD`/`ENTRYPOINT` (start command).

**Real-Time Example:**
```dockerfile
# Base image
FROM python:3.11-slim

# Set working directory
WORKDIR /app

# Install dependencies first (separate layer - better caching)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY . .

# Create non-root user (security)
RUN adduser --disabled-password --gecos '' appuser
USER appuser

# Document port
EXPOSE 8080

# Health check
HEALTHCHECK --interval=30s --timeout=3s \
  CMD curl -f http://localhost:8080/health || exit 1

# Start command
CMD ["python", "app.py"]
```

**Key Points to Remember:**
- Each instruction = one image layer
- Order matters: put rarely-changing instructions first (base, deps) for better caching
- `COPY requirements.txt` before `COPY . .` — pip install cached unless requirements change
- Never run as root (USER instruction)
- `.dockerignore` = exclude unnecessary files from build context
- Multi-stage builds: use separate stages for build and runtime

**Best Interview Line:**
"A well-written Dockerfile is optimized for two things: layer caching to make builds fast, and minimal final image size to make deployments secure and efficient."

**Common Follow-Up Questions:**
- What is layer caching? → Docker reuses unchanged layers — changing code doesn't reinstall dependencies
- What should be in .dockerignore? → `.git`, `node_modules`, `*.md`, test files, `.env`
- How do you run Dockerfile linting? → Hadolint: `hadolint Dockerfile`

---

### Q99. What is multi-stage Docker build?

**Simple Interview Answer:**
Multi-stage build uses multiple `FROM` statements in one Dockerfile. Each stage is a separate build environment. You compile/build in one stage (with all build tools), then copy only the final artifact to a clean, minimal runtime image. This produces small, secure final images without build tools, compilers, or intermediate files.

**Real-Time Example:**
```dockerfile
# Stage 1: Build (has all build tools - large)
FROM golang:1.21 AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -o payment-service .

# Stage 2: Runtime (minimal - only the binary)
FROM gcr.io/distroless/static-debian11
WORKDIR /app
COPY --from=builder /app/payment-service .
EXPOSE 8080
USER nonroot:nonroot
ENTRYPOINT ["./payment-service"]
```
Result:
- Build stage (golang:1.21): ~800MB
- Final image (distroless): ~10MB
- No Go compiler, no source code, no build tools in final image

**Key Points to Remember:**
- Multiple FROM statements = multiple stages
- `COPY --from=stage-name` copies from a previous stage
- Final image contains only runtime artifacts
- Dramatically smaller images: Go app 800MB → 10MB
- Fewer vulnerabilities: fewer packages = smaller attack surface
- Named stages: `AS builder`, `AS tester`, `AS production`

**Best Interview Line:**
"Multi-stage builds are the single biggest security and size improvement you can make to your Docker images — build tools and source code have no place in production containers."

**Common Follow-Up Questions:**
- What is a distroless image? → Google's minimal images with no shell, package manager, or OS tools — just the runtime
- Can you use multiple stages for testing? → Yes: build stage → test stage (run tests) → production stage
- How do you debug a distroless container? → Use ephemeral debug container: `kubectl debug pod/name --image=busybox`

---

### Q100. How do you reduce Docker image size?

**Simple Interview Answer:**
1. **Multi-stage builds:** build in full image, copy artifact to minimal runtime image
2. **Use smaller base images:** `alpine` (5MB), `distroless` (2-20MB) instead of `ubuntu` (77MB)
3. **Combine RUN commands:** `RUN apt-get update && apt-get install -y pkg && rm -rf /var/lib/apt/lists/*`
4. **No dev dependencies in production:** `pip install --no-dev` or `npm install --production`
5. **.dockerignore:** exclude `.git`, `node_modules`, test files, docs
6. **Remove package cache:** `--no-cache-dir` for pip, `apt-get clean`

**Real-Time Example:**
```dockerfile
# BAD: 450MB
FROM python:3.11
RUN apt-get update
RUN apt-get install -y gcc
RUN pip install -r requirements.txt
COPY . .

# GOOD: 85MB
FROM python:3.11-slim AS builder
RUN apt-get update && apt-get install -y --no-install-recommends gcc \
    && rm -rf /var/lib/apt/lists/*
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

FROM python:3.11-slim
COPY --from=builder /usr/local/lib/python3.11/site-packages/ /usr/local/lib/python3.11/site-packages/
COPY . .
CMD ["python", "app.py"]
```

**Key Points to Remember:**
- `alpine` = small but can cause issues with glibc; `slim` = safer choice for Python/Node
- Combine RUN statements: each RUN = one layer; separate RUNs = bloated layers
- Remove apt cache: `rm -rf /var/lib/apt/lists/*`
- Use `--no-install-recommends` with apt
- `docker history image-name` shows layer sizes
- `dive` tool: analyze image layer by layer for optimization

**Best Interview Line:**
"A smaller image is a faster image and a more secure image — every unnecessary package is a potential CVE waiting to be discovered."

**Common Follow-Up Questions:**
- What is the `dive` tool? → Docker image analyzer that shows layer-by-layer content for optimization
- When should you NOT use alpine? → When app needs glibc (Java, some Python libs) — alpine uses musl libc
- What is a scratch image? → Completely empty base image — used for Go static binaries: `FROM scratch`

---

### Q101. How do you scan Docker images?

**Simple Interview Answer:**
I scan Docker images for vulnerabilities (CVEs) before pushing to the registry and again before deployment. Tools: **Trivy** (most popular, fast, open-source), **Snyk**, **ECR enhanced scanning**. Scanning checks the OS packages and language-specific dependencies against known CVE databases. In CI/CD, fail the build if CRITICAL or HIGH severity vulnerabilities are found.

**Real-Time Example:**
```bash
# Scan with Trivy in CI pipeline
trivy image \
  --exit-code 1 \           # fail pipeline if vulnerabilities found
  --severity CRITICAL,HIGH \ # only fail on CRITICAL and HIGH
  --ignore-unfixed \         # ignore CVEs with no fix available
  ${ECR_URL}/payment-service:${GIT_SHA}

# Output example:
# payment-service:abc123
# ┌──────────────┬───────────┬──────────┬──────────────┐
# │ Library      │ CVE       │ Severity │ Fixed Version│
# ├──────────────┼───────────┼──────────┼──────────────┤
# │ openssl      │ CVE-2023-x│ CRITICAL │ 3.0.8        │
# └──────────────┴───────────┴──────────┴──────────────┘
# Build FAILED
```

**Key Points to Remember:**
- Trivy: scans OS packages + language deps (pip, npm, Maven)
- Scan before push to registry
- ECR enhanced scanning: automatic scan on push + scheduled
- CRITICAL: block deployment; HIGH: warn or block; MEDIUM: report
- `.trivyignore`: suppress known false positives with justification
- Re-scan regularly: new CVEs discovered daily even for old images
- Runtime scanning: Sysdig/Falco for detecting threats in running containers

**Best Interview Line:**
"Image scanning is non-negotiable in production — a vulnerability found in CI costs 5 minutes to fix; the same vulnerability exploited in production costs customers and credibility."

**Common Follow-Up Questions:**
- What is ECR enhanced scanning? → Uses Inspector to scan images for CVEs on push and on schedule
- How do you handle CVEs with no fix? → Document in `.trivyignore` with reason, set a review date
- What is SBOM? → Software Bill of Materials — full list of components in a container image

---

### Q102. What is image tag strategy?

**Simple Interview Answer:**
Image tags identify specific versions of a Docker image. Strategy for production:
- **Git SHA tag:** `payment-service:abc123def` — uniquely identifies the exact commit that built the image. Best for traceability.
- **Semantic version:** `payment-service:v2.1.0` — human-readable, good for public releases.
- **Never use `latest` in production:** `latest` is not immutable — it changes with every build, making rollback impossible.

**Real-Time Example:**
```bash
# CI/CD tags image with multiple tags
IMAGE_TAG="${GIT_BRANCH}-${GIT_SHA_SHORT}"  # e.g., main-abc1234
# Also tag with semantic version from git tag
if [[ "$GIT_TAG" =~ ^v[0-9] ]]; then
  docker tag app:${GIT_SHA} app:${GIT_TAG}
fi

# ECR: payment-service:main-abc1234
# ECR: payment-service:v2.1.0 (on release tag)
# Never: payment-service:latest in production deployment
```

**Key Points to Remember:**
- `latest` = mutable, unreliable, breaks reproducibility
- Git SHA = immutable, traceable to exact code
- Semantic versioning: good for external APIs and libraries
- `BRANCH-SHA`: shows which branch built it
- Immutable tags: enable in ECR to prevent overwriting
- Helm: always set `image.tag` explicitly, never rely on default `latest`

**Best Interview Line:**
"Using Git SHA as the image tag creates a direct, unbreakable link between a running container and the exact line of code, the CI run, and the security scan that produced it."

**Common Follow-Up Questions:**
- How do you prevent using `latest` in production? → Admission controller policy or `--set image.tag=${SHA}` in CI/CD
- What is immutable tag in ECR? → ECR setting: cannot overwrite an existing tag — forces new tag for each push
- How do you clean up old images in ECR? → ECR lifecycle policies: expire images older than N days or keep only N images

---

### Q103. How do you push image to ECR?

**Simple Interview Answer:**
```bash
# 1. Authenticate to ECR
aws ecr get-login-password --region us-east-1 | \
  docker login --username AWS --password-stdin \
  123456789.dkr.ecr.us-east-1.amazonaws.com

# 2. Build image
docker build -t payment-service:v1.0 .

# 3. Tag with ECR URL
docker tag payment-service:v1.0 \
  123456789.dkr.ecr.us-east-1.amazonaws.com/payment-service:v1.0

# 4. Push
docker push 123456789.dkr.ecr.us-east-1.amazonaws.com/payment-service:v1.0
```

**Real-Time Example:**
In GitLab CI:
```yaml
build-and-push:
  script:
    - aws ecr get-login-password --region $AWS_REGION |
        docker login --username AWS --password-stdin $ECR_URL
    - docker buildx build
        --platform linux/amd64
        --cache-from $ECR_URL/payment-service:latest
        --tag $ECR_URL/payment-service:$CI_COMMIT_SHA
        --push .
```
IAM role for runner needs: `ecr:GetAuthorizationToken`, `ecr:BatchCheckLayerAvailability`, `ecr:PutImage`, etc.

**Key Points to Remember:**
- ECR auth token expires every 12 hours
- In CI: use IAM role (IRSA or OIDC), never hardcoded credentials
- `docker buildx` for multi-platform builds (amd64 + arm64)
- Create ECR repository first: `aws ecr create-repository --repository-name payment-service`
- Enable scan-on-push for security: `--image-scanning-configuration scanOnPush=true`
- ECR lifecycle policy: clean up old images automatically

**Best Interview Line:**
"ECR is the natural home for Docker images in AWS — it integrates natively with EKS, IAM, and ECR scanning, so there is no need for a separate registry when you are on AWS."

**Common Follow-Up Questions:**
- How do EKS nodes pull from ECR? → Node IAM role has ECR pull permissions; no credentials needed
- Can you use ECR across AWS accounts? → Yes, ECR cross-account permissions via ECR resource policy
- What is ECR replication? → Replicate images to other regions/accounts for latency or DR

---

### Q104. How do you debug a container that fails to start?

**Simple Interview Answer:**
1. `docker ps -a` or `kubectl get pods` — see container status and restart count
2. `docker logs <container-id>` or `kubectl logs pod/name --previous` — get crash output
3. Check exit code: `docker inspect <container> | grep ExitCode`
4. Run interactively to debug: `docker run -it --entrypoint sh image:tag`
5. Check: environment variables missing? File not found? Port conflict? Wrong command?

**Real-Time Example:**
Container exits immediately:
```bash
docker run payment-service:v1.0
# Container starts and exits

docker logs <container-id>
# Output: Error: Cannot find config file at /app/config.yaml

# Debug: run with sh to explore
docker run -it --entrypoint sh payment-service:v1.0
ls /app/  # config.yaml missing!
# Root cause: COPY command in Dockerfile had wrong path
# Fix: correct the COPY instruction, rebuild
```

**Key Points to Remember:**
- Exit code 0: success; non-zero: failure
- Exit code 137: OOMKilled (container killed by OS for too much memory)
- Exit code 1: application error
- `-it --entrypoint sh`: override entrypoint to get a shell
- For distroless (no shell): add debug stage or use `kubectl debug`
- Check Dockerfile: is the CMD/ENTRYPOINT correct?
- Check volumes: is the required file actually mounted?

**Best Interview Line:**
"Debugging a failing container is systematic: get the logs, get the exit code, then simulate the startup interactively — the container always tells you why it failed if you know how to ask."

**Common Follow-Up Questions:**
- What if the container doesn't have a shell? → Use debug image: `docker run --rm -it --volumes-from <container> busybox sh`
- How do you debug a K8s pod with no shell? → `kubectl debug pod/name -it --image=busybox --copy-to=debug-pod`
- What is the difference between docker logs and kubectl logs? → docker logs: local container; kubectl logs: pod in cluster (may be from any node)

---

### Q105. What is the difference between CMD and ENTRYPOINT?

**Simple Interview Answer:**
- **CMD:** Provides the default command to run when starting a container. Can be completely overridden by passing arguments to `docker run`.
- **ENTRYPOINT:** Defines the executable that always runs. Arguments from CMD (or docker run) are appended to ENTRYPOINT. Cannot be easily overridden (need `--entrypoint` flag).
- **Best practice:** Use ENTRYPOINT for the main executable, CMD for default arguments that users can override.

**Real-Time Example:**
```dockerfile
# Pattern: ENTRYPOINT + CMD
ENTRYPOINT ["python", "app.py"]
CMD ["--port", "8080"]

# Default: runs `python app.py --port 8080`
docker run payment-service

# Override port: runs `python app.py --port 9090`
docker run payment-service --port 9090

# Shell form (avoid in production - doesn't handle signals properly)
CMD python app.py     # BAD - doesn't pass SIGTERM to app
CMD ["python","app.py"]  # GOOD - exec form, handles signals
```

**Key Points to Remember:**
- CMD: default arguments, easily overridden
- ENTRYPOINT: fixed executable, always runs
- Exec form `["cmd", "arg"]`: recommended — handles SIGTERM for graceful shutdown
- Shell form `CMD cmd arg`: runs in shell — PID 1 is shell, not app — signals not forwarded
- `--entrypoint sh` flag: override ENTRYPOINT (for debugging)
- Together: ENTRYPOINT = the program; CMD = default arguments

**Best Interview Line:**
"Always use exec form (JSON array) for CMD and ENTRYPOINT in production — shell form means your app never receives SIGTERM, and containers get force-killed instead of shutting down gracefully."

**Common Follow-Up Questions:**
- Why does exec form matter for signals? → Shell form: SIGTERM goes to shell, not app; exec form: SIGTERM goes directly to app
- What is PID 1 in a container? → The first process (should be your app) — if shell gets SIGTERM, app is killed with SIGKILL
- What is `tini`? → Tiny init system for containers — properly handles PID 1 responsibilities and signal forwarding

---

## SECTION 9: MONITORING / LOGGING QUESTIONS

---

### Q106. What is Prometheus?

**Simple Interview Answer:**
Prometheus is an open-source monitoring and alerting system. It scrapes (pulls) metrics from configured targets (applications, Kubernetes nodes, pods) at regular intervals via HTTP. Metrics are stored as time-series data with labels. You query data using PromQL. Prometheus triggers alerts based on rules, which are routed to notification channels (Slack, PagerDuty) via Alertmanager.

**Real-Time Example:**
```
Prometheus server (runs in cluster)
  ↓ scrapes every 30 seconds
/metrics endpoint on each pod (HTTP)
  ↓ stores
Time-series DB: {job="payment-service", instance="pod-ip:8080"}
  ↓ query with PromQL
rate(http_requests_total{status="500"}[5m]) > 0.01
  ↓ alert fires if true
Alertmanager → Slack: "Payment service 5xx error rate > 1%"
```
Application exposes metrics using Prometheus client library (Python: `prometheus_client`, Go: `prometheus/client_golang`).

**Key Points to Remember:**
- Pull-based: Prometheus pulls metrics (vs push-based like CloudWatch)
- ServiceMonitor CRD: tells Prometheus what to scrape (in Kubernetes)
- PromQL: powerful query language — `rate()`, `increase()`, `histogram_quantile()`
- Metrics types: Counter, Gauge, Histogram, Summary
- Labels: multi-dimensional data (filter by namespace, service, env)
- Retention: default 15 days; use Thanos/Cortex for long-term storage

**Best Interview Line:**
"Prometheus is the backbone of Kubernetes observability — with ServiceMonitors auto-discovering pods and PromQL alerting on business metrics, it gives full visibility into cluster and application health."

**Common Follow-Up Questions:**
- What is the difference between Prometheus and CloudWatch? → Prometheus: multi-dimensional, PromQL, K8s-native; CloudWatch: AWS-managed, simpler, not K8s-aware
- What is Thanos? → Prometheus extension for long-term storage, global querying across multiple Prometheus instances
- What is a ServiceMonitor? → CRD that tells Prometheus Operator which services to scrape

---

### Q107. What is Grafana?

**Simple Interview Answer:**
Grafana is an open-source visualization and dashboarding tool. It connects to data sources like Prometheus, CloudWatch, Elasticsearch, and Loki, and creates rich dashboards with graphs, charts, tables, and alerts. It is the visualization layer that makes Prometheus metrics human-readable. Teams use Grafana to monitor application health, infrastructure metrics, business KPIs, and SLOs.

**Real-Time Example:**
Grafana dashboards in production:
- **EKS Cluster dashboard:** Node CPU/memory, pod count, OOMKilled pods
- **Application dashboard:** Request rate (RPS), error rate, P99 latency, DB connections
- **Business dashboard:** Transactions per second, payment success rate, API response times
- **SLO dashboard:** Error budget burn rate, availability over 30 days

Grafana alerts: if payment success rate drops below 99% → alert fires → Slack + PagerDuty.

**Key Points to Remember:**
- Grafana: visualization only — it does not store data
- Data sources: Prometheus, CloudWatch, Elasticsearch, Loki, InfluxDB, etc.
- Dashboards: save as JSON, version control in Git
- Grafana Alerts: alternative to Alertmanager for simpler alerting
- Variables: dynamic dashboards (dropdown for namespace, service, env)
- Grafana Cloud: managed Grafana + Prometheus + Loki by Grafana Labs

**Best Interview Line:**
"Grafana turns raw metrics into actionable insights — a well-designed dashboard means any engineer can walk into an incident, look at the screen, and immediately know what is broken."

**Common Follow-Up Questions:**
- What is Loki? → Prometheus-like log aggregation by Grafana Labs (label-based, not full-text index)
- How do you version control Grafana dashboards? → Export as JSON, store in Git, use Grafana provisioning or Grafana operator
- What is Grafana OnCall? → Grafana's incident management and on-call scheduling tool

---

### Q108. What is Elastic Stack?

**Simple Interview Answer:**
Elastic Stack (formerly ELK Stack) is a centralized logging and search platform:
- **Elasticsearch:** Distributed search and analytics engine — stores and indexes logs
- **Logstash / Beats (Filebeat/Fluent Bit):** Log shipper — collects logs from sources and sends to Elasticsearch
- **Kibana:** Web UI for searching, visualizing, and exploring logs stored in Elasticsearch

In Kubernetes: Fluent Bit (lightweight agent as DaemonSet) → collects container logs → sends to Elasticsearch → search in Kibana.

**Real-Time Example:**
```
Pod logs (stdout/stderr)
     ↓ Fluent Bit DaemonSet (reads /var/log/containers/)
     ↓ parses JSON logs, adds metadata (pod name, namespace, env)
Elasticsearch cluster (3 nodes, indexed by time)
     ↓
Kibana
  - Search: `kubernetes.namespace:production AND level:ERROR`
  - Dashboard: Error count over time per service
  - Alerts: send email if error count > 100 in 5 minutes
```

**Key Points to Remember:**
- Fluent Bit: lightweight, preferred for Kubernetes (vs Logstash which is heavy)
- Elasticsearch: highly scalable, full-text search, JSON documents
- Kibana: Discover (search), Visualize (charts), Dashboard, Alerts
- Index pattern: `k8s-logs-*` — daily rotated indices
- ILM (Index Lifecycle Management): auto-delete old indices to control storage cost
- Alternatives: OpenSearch (AWS, open-source fork), Grafana Loki (cheaper)

**Best Interview Line:**
"Elastic Stack gives you a Google-like search experience over all your application logs — finding a specific error across 50 services in 500 million log lines takes under 1 second."

**Common Follow-Up Questions:**
- What is the difference between Fluent Bit and Fluentd? → Fluent Bit: lightweight C, less memory; Fluentd: Ruby, more plugins
- What is AWS OpenSearch? → AWS managed Elasticsearch (after AWS forked from Elastic)
- How do you control Elasticsearch storage cost? → ILM policies: move hot→warm→cold→delete based on age

---

### Q109. Difference between metrics and logs.

**Simple Interview Answer:**
- **Metrics:** Numerical, time-series data about a system's state. Aggregated values: CPU %, request count, error rate, latency percentiles. Efficient to store, fast to query. Used for dashboards and alerting.
- **Logs:** Textual records of discrete events. Rich detail about what happened: request details, error messages, stack traces. Expensive to store, slower to search. Used for debugging and forensics.
- **Traces:** End-to-end record of a single request's path through multiple services. Used for distributed system debugging.

**Real-Time Example:**
Scenario: Payment service has high latency.

Metrics: Grafana shows P99 latency jumped from 200ms to 2000ms at 14:32. Error rate increased to 5%. This tells you WHAT and WHEN.

Logs: Kibana query for `14:32 service=payment level=ERROR` → shows `Database connection timeout after 1500ms` — tells you WHY.

Traces: Jaeger shows the specific SQL query that is slow — tells you EXACTLY WHERE.

**Key Points to Remember:**
- Metrics: aggregated numbers, efficient, for trending/alerting
- Logs: event records, detailed, for debugging
- Traces: request flow across services, for distributed debugging
- Three pillars of observability: metrics + logs + traces
- Use metrics for alerting; use logs for investigation; use traces for root cause
- Cardinality: metrics have low cardinality (few label values); logs have infinite variety

**Best Interview Line:**
"Metrics tell you something is wrong; logs tell you what went wrong; traces tell you exactly where in your distributed system it went wrong — you need all three for true observability."

**Common Follow-Up Questions:**
- What is cardinality in metrics? → Number of unique label combinations — high cardinality (user ID as label) crashes Prometheus
- What is structured logging? → JSON logs with consistent fields — machine-parseable, better for ELK filtering
- What is distributed tracing? → Following a single request's path across multiple microservices

---

### Q110. What metrics do you monitor for Kubernetes?

**Simple Interview Answer:**
Node metrics: CPU utilization, memory utilization, disk I/O, network I/O, disk pressure, node condition (Ready/NotReady).
Pod metrics: CPU/memory requests vs limits, CPU throttling percentage, OOM kills, pod restart count, pod ready status.
Kubernetes control plane: API server latency, etcd latency, scheduler queue depth.
Workload metrics: deployment rollout status, replica availability.

**Real-Time Example:**
Key PromQL queries I use:
```promql
# Node CPU usage
1 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) by (node)

# Pod memory usage vs limit
container_memory_usage_bytes / container_spec_memory_limit_bytes

# CPU throttling (causes latency spikes)
rate(container_cpu_throttled_seconds_total[5m]) > 0

# OOMKilled in last 5 minutes
kube_pod_container_status_last_terminated_reason{reason="OOMKilled"} > 0

# Pending pods (node capacity issue)
kube_pod_status_phase{phase="Pending"} > 0
```

**Key Points to Remember:**
- CPU throttling: high throttling = latency spikes even without CPU OOM
- Memory usage vs limit: above 80% → OOMKill risk
- Pod restarts: > 5 restarts/hour = investigate
- Pending pods: cluster may need more nodes
- Deployment availability: `kube_deployment_status_replicas_available`
- Node disk pressure: Fluent Bit writes logs to disk — disk full = pod eviction

**Best Interview Line:**
"I monitor CPU throttling as closely as CPU utilization — a pod can be well within its limit but heavily throttled, causing latency spikes that look like application bugs but are actually resource constraint issues."

**Common Follow-Up Questions:**
- What is kube-state-metrics? → Exposes Kubernetes object state as Prometheus metrics (deployment replicas, pod status, etc.)
- What is metrics-server? → Provides CPU/memory metrics for HPA and kubectl top — not for long-term storage
- How do you get node metrics? → Node Exporter: DaemonSet that exposes hardware and OS metrics

---

### Q111. What metrics do you monitor for application health?

**Simple Interview Answer:**
The four golden signals for application monitoring (from Google SRE book):
1. **Latency:** Response time (P50, P95, P99) — how slow?
2. **Traffic:** Requests per second — how much load?
3. **Errors:** Error rate (5xx, exceptions) — how broken?
4. **Saturation:** Resource utilization — how full?

Additional: DB connection pool usage, queue depth, cache hit rate, business metrics (transactions/second, payment success rate).

**Real-Time Example:**
SLO-based monitoring for payment service:
- Error rate SLO: < 0.1% errors over 30 days
- Latency SLO: P99 < 500ms over 30 days

Prometheus alerts:
```promql
# Error rate alert
rate(http_requests_total{status=~"5.."}[5m]) /
rate(http_requests_total[5m]) > 0.001  # > 0.1%

# P99 latency alert
histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m])) > 0.5
```

**Key Points to Remember:**
- Four golden signals: latency, traffic, errors, saturation
- Always monitor both P99 and P50 — averages hide problems
- Business metrics: don't just monitor infra, monitor business outcomes
- DB connection pool: if maxed out → requests queue up → latency spike
- Cache hit rate: if hit rate drops → more DB calls → latency increase
- Alert on burn rate, not just threshold (SLO burn rate alerts)

**Best Interview Line:**
"The four golden signals are not just monitoring best practice — they are the minimum set of metrics that tells you whether users are experiencing your application as designed."

**Common Follow-Up Questions:**
- What is P99 latency? → 99th percentile — 99% of requests are faster than this value
- What is error budget? → Time/requests allowed to fail while still meeting SLO
- What is a RED method? → Rate, Errors, Duration — similar to golden signals for services

---

### Q112. How do you create alerts?

**Simple Interview Answer:**
In Prometheus: write alert rules in YAML (PrometheusRule CRD) defining a PromQL expression and a threshold. When the expression is true for the specified duration, Prometheus sends the alert to Alertmanager. Alertmanager routes the alert to the right channel (Slack, PagerDuty, email) based on labels (severity, team).

**Real-Time Example:**
```yaml
# PrometheusRule CRD
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: payment-service-alerts
spec:
  groups:
  - name: payment.alerts
    rules:
    - alert: HighErrorRate
      expr: |
        rate(http_requests_total{service="payment",status=~"5.."}[5m]) /
        rate(http_requests_total{service="payment"}[5m]) > 0.01
      for: 5m  # must be true for 5 min before firing
      labels:
        severity: critical
        team: backend
      annotations:
        summary: "Payment service error rate > 1%"
        runbook_url: "https://wiki/runbooks/payment-high-error-rate"
```
Alertmanager routes: `severity: critical` → PagerDuty (page on-call) + Slack #incidents.

**Key Points to Remember:**
- `for` duration: prevents alerting on short spikes (reduces false positives)
- Labels: used for routing (`severity`, `team`, `env`)
- Annotations: human-readable info, runbook link
- Alertmanager: groups, routes, inhibits duplicate alerts
- Grouping: combine related alerts into one notification
- Silences: mute known alerts during maintenance windows

**Best Interview Line:**
"Good alerts have three qualities: they are actionable (you know what to do), they are accurate (low false positive rate), and they link to a runbook so any on-call engineer can respond at 3 AM."

**Common Follow-Up Questions:**
- What is Alertmanager? → Routes, deduplicates, groups, and silences Prometheus alerts
- What is inhibition in Alertmanager? → Suppress child alerts when parent alert fires (e.g., node down suppresses pod down alerts)
- How do you reduce alert fatigue? → Group related alerts, tune `for` duration, implement proper SLO-based alerting

---

### Q113. How do you troubleshoot high CPU usage in pods?

**Simple Interview Answer:**
1. `kubectl top pods -n namespace` — identify which pod has high CPU
2. Check Grafana: is CPU steadily high or spiking? Is it throttled?
3. `kubectl logs pod/name` — app throwing errors? Infinite loop? High concurrency?
4. `kubectl exec -it pod/name -- sh` then `top` or `ps aux` — see which process inside pod is using CPU
5. Profile the application: check for CPU-intensive code paths, N+1 queries, missing caches
6. Check if HPA is scaling (more traffic = expected higher CPU)

**Real-Time Example:**
Grafana shows payment-service pods at 95% CPU for 30 minutes. No traffic spike.
`kubectl exec -it payment-service-xyz -- sh` → `top` → PID 1 (python) at 99%.
`kubectl logs` → repeated `WARN: Redis connection timeout, falling back to database` every 100ms.
Root cause: Redis was down → every request hitting DB → CPU spike from DB query load.
Fix: Restart Redis, add Redis health check, add circuit breaker to fallback logic.

**Key Points to Remember:**
- Distinguish: expected CPU increase (high traffic) vs unexpected (code bug, external dependency failure)
- `kubectl top pod`: real-time CPU; Prometheus: historical trend
- CPU throttling ≠ CPU maxed out — throttled pod is limited below its limit
- Profile first, optimize second — don't guess the bottleneck
- Common causes: N+1 queries, missing cache, tight loops, GC pressure (Java), regex on large strings
- Fix resource cause, not just increase the limit

**Best Interview Line:**
"Before increasing CPU limits, I always investigate why CPU is high — 90% of the time it is an application behavior change, not a resource shortage, and just raising the limit masks the real problem."

**Common Follow-Up Questions:**
- What is CPU throttling? → Container's CPU usage exceeds limit → kernel throttles it → latency spikes
- How do you detect CPU throttling? → `container_cpu_throttled_seconds_total` metric in Prometheus
- What is profiling? → Recording which code paths consume CPU — tools: py-spy (Python), async-profiler (Java)

---

### Q114. How do you troubleshoot memory leak?

**Simple Interview Answer:**
1. Grafana: container memory usage growing over time but never releasing → classic memory leak pattern
2. `kubectl top pod` or Prometheus `container_memory_working_set_bytes` → trending up
3. Check if pod is OOMKilled (`kubectl describe pod` shows `OOMKilled` in last state)
4. Application-level: use memory profiler to find objects that accumulate without being garbage collected
5. Short-term fix: temporarily increase memory limit to prevent OOMKills while fixing the root cause
6. Long-term fix: fix the leak in code, add memory usage to code review checklist

**Real-Time Example:**
Grafana alert: "Payment service memory > 80% of limit for 30 minutes, trending up."
`kubectl logs payment-service --previous` → OOMKilled.
Analysis: Memory grew by 50MB every hour.
Root cause: In-memory cache had no eviction policy — cached every DB result forever.
Fix: Added LRU cache with max size limit and TTL expiration.
Verified: Memory stabilized at 200MB after fix.

**Key Points to Remember:**
- Gradual upward trend in memory = likely leak (vs spike = request-driven)
- OOMKill is the symptom; leak is the cause
- Java: heap dump analysis with JVisualVM or Eclipse MAT
- Python: `tracemalloc` or `memory_profiler`
- Go: pprof memory profiling
- Pod restarts hide the problem temporarily — fix the code
- Set memory limit = 1.5x observed stable memory usage

**Best Interview Line:**
"A memory leak shows up in monitoring as a slow, relentless upward trend — the moment I see memory growing without a corresponding traffic increase, I start looking for objects that are growing without being released."

**Common Follow-Up Questions:**
- What is the difference between memory leak and memory spike? → Leak: memory grows over time, never released; Spike: temporary increase, returns to baseline
- How do you analyze a Java heap dump? → `jmap -dump:heap.hprof <pid>`, analyze with Eclipse MAT or JProfiler
- What is a Go pprof endpoint? → Built-in Go profiling endpoint exposed via HTTP for heap/goroutine analysis

---

### Q115. How do you monitor deployment success/failure?

**Simple Interview Answer:**
I monitor deployments through: 1) **Pipeline status** — pipeline jobs pass/fail. 2) **Rollout status** — `kubectl rollout status deployment/name` returns success/failure. 3) **Health metrics** — after deployment, watch Grafana for error rate and latency changes for 10-15 minutes. 4) **Smoke tests** — automated post-deployment test hitting key endpoints. 5) **ArgoCD sync status** — Synced means desired state matches cluster.

**Real-Time Example:**
Post-deployment monitoring checklist:
```
1. helm upgrade --install ... --atomic (fails fast if pods don't start)
2. kubectl rollout status deployment/payment-service (verifies rolling update complete)
3. Smoke test job: curl https://api.example.com/health → expect 200
4. Grafana watch: error rate, latency, pod count for 10 mins
5. Prometheus alert: no new alerts fired?
6. Slack notification: "✅ Payment-service v2.1 deployed successfully"
```
If any step fails → automatic rollback + Slack notification: "❌ Deployment failed, rolling back..."

**Key Points to Remember:**
- Define "success": pods running + health check passing + business metrics normal
- `--atomic` in Helm: waits for pods to be ready before declaring success
- Smoke tests: more reliable than just pod status
- Watch for 10-15 mins after deployment: some issues take time to appear
- Deployment event markers in Grafana: see correlation between deploy time and metrics change
- ArgoCD: green = Synced + Healthy = successful deployment

**Best Interview Line:**
"Deployment success is not just 'pods are running' — it is error rate normal, latency acceptable, business metrics unchanged, and smoke tests passing for at least 10 minutes."

**Common Follow-Up Questions:**
- What is a deployment marker in Grafana? → Vertical line on charts showing when a deployment happened
- How do you automate smoke tests? → Post-deployment job in CI/CD or K8s Job with curl/pytest
- What is a synthetic transaction? → Automated user-like request that validates end-to-end functionality

---

### Q116. What is distributed tracing?

**Simple Interview Answer:**
Distributed tracing tracks a single request as it flows through multiple microservices. Each service adds a trace span with timing information. All spans from one request are collected and visualized as a single trace — showing exactly how much time was spent in each service, and where the bottleneck is. Tools: Jaeger, Zipkin, AWS X-Ray, OpenTelemetry.

**Real-Time Example:**
User request: POST /payment takes 3 seconds (user complains it's slow).

Without tracing: you look at each service log individually — hard to correlate.

With Jaeger tracing:
```
Total: 3000ms
├── API Gateway: 5ms
├── Auth Service: 20ms
├── Payment Service: 2950ms  ← SLOW
│   ├── DB Query (SELECT): 2800ms  ← ROOT CAUSE
│   ├── Fraud Check: 100ms
│   └── Response serialization: 50ms
└── Response: 5ms
```
Immediately see: the slow DB query in Payment Service is the bottleneck. One missing index on the transactions table.

**Key Points to Remember:**
- Trace = collection of spans from one request
- Span = one operation in one service (DB call, HTTP call, etc.)
- Trace ID: propagated in headers (X-Trace-Id) across services
- OpenTelemetry: vendor-neutral instrumentation standard
- Jaeger: open-source tracing backend (CNCF)
- AWS X-Ray: managed tracing for AWS services
- Sampling: don't trace 100% of requests — trace 1-5% for performance

**Best Interview Line:**
"Distributed tracing is the GPS for debugging microservices — without it you are guessing which service caused the slowness; with it you see the exact code path and time spent at every hop."

**Common Follow-Up Questions:**
- What is OpenTelemetry? → CNCF project for vendor-neutral metrics, logs, and traces instrumentation
- What is context propagation? → Passing the trace ID through HTTP headers so all services can correlate spans
- What is tail-based sampling? → Record traces only for slow or error requests — more valuable than random sampling

---

### Q117. What is SLO/SLA/SLI?

**Simple Interview Answer:**
- **SLI (Service Level Indicator):** A quantitative measurement of service quality. Example: "request success rate" = successful requests / total requests.
- **SLO (Service Level Objective):** The target value for an SLI. Internal goal. Example: "99.9% of requests succeed over a rolling 30-day window."
- **SLA (Service Level Agreement):** The contractual commitment to customers. Example: "We guarantee 99.9% uptime or provide service credits." SLA is typically looser than SLO — if SLO is met, SLA is definitely met.

**Real-Time Example:**
For a payment API:
- **SLI:** Successful payments / total payment attempts
- **SLO:** 99.9% success rate over 30 days (internal target)
- **SLA:** 99.5% success rate in customer contract (customer-facing commitment)
- **Error budget:** 0.1% failures allowed = 43.8 minutes downtime per month
- When error budget is 50% consumed → slow down deployments, focus on reliability

**Key Points to Remember:**
- SLI: the metric you measure
- SLO: the target you aim for (internal, aspirational)
- SLA: the contract you sign (external, consequences for breach)
- Error budget: amount of failure allowed = 100% - SLO
- Error budget burn rate: how fast you are consuming the budget
- SLO-based alerting is better than threshold alerting (alerts on burn rate)

**Best Interview Line:**
"SLOs make reliability a data-driven conversation — instead of 'the system is down', you say 'we have consumed 80% of our error budget and need to stop deploying new features until it recovers.'"

**Common Follow-Up Questions:**
- What is error budget policy? → Rules for what to do when error budget runs low: halt deployments, freeze changes
- How do you calculate uptime SLO? → Uptime minutes / total minutes in 30 days × 100%
- What is 99.9% in downtime? → 43.8 minutes per month; 99.99% = 4.38 minutes

---

### Q118. How do you design production monitoring?

**Simple Interview Answer:**
Production monitoring follows the "three pillars" approach:
1. **Metrics (Prometheus + Grafana):** RED metrics per service, infrastructure metrics, SLO dashboards, alert rules
2. **Logs (ELK/OpenSearch + Fluent Bit):** Centralized log aggregation, structured JSON logs, retention policy, search + alert
3. **Traces (Jaeger/X-Ray):** Distributed tracing for cross-service debugging, sampling at 1-5%

Plus: synthetic monitoring (uptime checks), cost monitoring, security event monitoring.

**Real-Time Example:**
```
Production Monitoring Stack:
├── Infrastructure: Prometheus + Node Exporter + Kube-state-metrics
├── Application: Custom Prometheus metrics (RED + business metrics)
├── Dashboards: Grafana (per service + SLO + executive summary)
├── Alerting: Prometheus rules → Alertmanager → PagerDuty (critical), Slack (warning)
├── Logs: Fluent Bit → Elasticsearch → Kibana
├── Traces: OpenTelemetry → Jaeger
├── Uptime: Blackbox Exporter + Route53 health checks
└── Cost: AWS Cost Explorer + Kubecost (Kubernetes cost allocation)
```

**Key Points to Remember:**
- Alert only on what is actionable — no alert without runbook
- SLO dashboards: visible to engineers AND management
- Log retention: 90 days hot (Elasticsearch), 1 year cold (S3)
- On-call rotation with escalation policy
- Runbooks for every production alert
- Regular review: remove noisy alerts, tune thresholds

**Best Interview Line:**
"Good monitoring is not about having more dashboards — it is about having the right alerts that fire for the right reasons, with clear runbooks so any engineer can respond confidently at 3 AM."

**Common Follow-Up Questions:**
- What is Kubecost? → Tool to allocate Kubernetes resource costs by namespace/team/deployment
- What is a runbook? → Step-by-step guide for responding to an alert or incident
- How do you onboard new engineers to monitoring? → Dashboard tour + runbook walkthrough + shadow on-call rotation

---

### Q119. How do you reduce alert noise?

**Simple Interview Answer:**
1. **Tune `for` duration:** Alert must be true for 5+ minutes, not just a brief spike
2. **Group related alerts:** Alertmanager grouping — one alert for "3 pods down" instead of 3 separate alerts
3. **Inhibition:** Suppress child alerts when parent alert fires (node down → suppress pod alerts on that node)
4. **Silences:** Mute alerts during planned maintenance windows
5. **Fix flaky alerts:** Root cause alerts that fire and auto-resolve repeatedly
6. **Alert on burn rate, not instantaneous threshold:** SLO burn rate alerts have lower false positive rate

**Real-Time Example:**
Before: 50 alerts per week, on-call ignores most → alert fatigue → real alert missed.
After:
- Merged 15 pod restart alerts into 1 deployment health alert
- Added `for: 10m` to CPU alerts (was: 1m)
- Added node-down inhibition → 8 pod alerts suppressed per node failure
- Fixed root cause of 3 recurring disk space alerts (added log rotation)
Result: 8 alerts per week, all actionable.

**Key Points to Remember:**
- Alert fatigue is as dangerous as having no alerts
- Every alert should require a human action — if it resolves itself, question the alert
- `for` duration filter: 5-15 minutes for most alerts
- Group: node + all pods on node = 1 incident, not N+1 alerts
- Inhibit: parent-child relationships (cluster down → suppress app alerts)
- Review alerts monthly: remove anything with > 80% no-action rate

**Best Interview Line:**
"Alert noise is a technical debt problem — each false alarm trains engineers to ignore alerts, and the day a real incident fires at 2 AM, nobody will respond quickly enough."

**Common Follow-Up Questions:**
- What is Alertmanager inhibition? → Suppresses certain alerts when a higher-level alert is active
- What is alert burn rate? → Rate at which error budget is consumed — better signal than point-in-time threshold
- What is a dead man's switch alert? → Alerts if monitoring stops sending data — catches monitoring failures

---

### Q120. How do you create dashboards for management?

**Simple Interview Answer:**
Management dashboards focus on business outcomes and SLOs, not technical details. They show: service availability (%), response time trends, error rates, deployment frequency, and business metrics (transactions processed, API success rate). Use Grafana with large, clear numbers and traffic-light colors (green/yellow/red). Keep it simple — executives need quick understanding, not PromQL.

**Real-Time Example:**
Executive Dashboard (visible on team TV):
```
┌─────────────────────────────────────┐
│ PRODUCTION HEALTH - Today           │
├──────────────┬──────────────────────┤
│ Availability │ 99.97% ✅            │
│ Error Rate   │ 0.03%  ✅            │
│ P99 Latency  │ 180ms  ✅            │
│ Deploys Today│ 3      ✅            │
│ Incidents    │ 0      ✅            │
├──────────────┴──────────────────────┤
│ [Request Rate Graph - last 24h]     │
│ [Error Rate Graph - last 24h]       │
└─────────────────────────────────────┘
```
Separate technical dashboard for engineers with pod CPU, memory, query times.

**Key Points to Remember:**
- Management: availability, error rate, latency, business metrics
- Engineers: CPU, memory, pod status, specific service metrics
- Traffic light: green < threshold, yellow = warning, red = breached SLO
- Time range: 24h or 7-day view for trend visibility
- Annotations: show deployment events on graphs
- Automated reports: Grafana PDF export or scheduled email reports

**Best Interview Line:**
"Management dashboards and engineering dashboards serve different audiences — management needs to know 'is the service healthy?'; engineers need to know 'which pod on which node is causing the problem?'"

**Common Follow-Up Questions:**
- What is Grafana's reporting feature? → Scheduled PDF/image reports sent via email
- How do you set up dashboard provisioning? → ConfigMaps with dashboard JSON in Grafana Helm chart
- What are Grafana template variables? → Dropdowns (service, namespace, env) to make one dashboard work for all environments

---

## SECTION 10: DEVSECOPS / SECURITY QUESTIONS

---

### Q121. What is DevSecOps?

**Simple Interview Answer:**
DevSecOps integrates security into every stage of the DevOps pipeline — from code writing to deployment to production. Instead of security being a separate phase at the end (which slows down delivery and finds issues too late), it is built into the development process. Developers, operations, and security engineers collaborate from day one. The goal is "shift left" — find and fix security issues as early as possible when they are cheapest to fix.

**Real-Time Example:**
Traditional (security last):
Dev → Build → Test → Deploy → [Security Audit] → (find issues) → Fix → Re-deploy (weeks of delay)

DevSecOps (security everywhere):
```
Code commit → GitLeaks (secret detection)
PR → SAST scan (SonarQube/Semgrep) 
Build → Dependency scan (OWASP)
Image → Trivy scan (CVE check)
Deploy → IaC scan (Checkov for Terraform)
Runtime → Falco (anomaly detection)
All → CloudTrail (audit logging)
```

**Key Points to Remember:**
- Shift left: catch security issues in development, not production
- Security as code: policies, scans defined in code and pipelines
- Not a bottleneck: automated scanning runs in parallel with build
- Developer responsibility: devs learn about security, not just ops
- Continuous compliance: automated checks for regulatory requirements
- Culture change: security is everyone's responsibility

**Best Interview Line:**
"DevSecOps is about making security invisible to developers — automated checks catch vulnerabilities as part of the normal workflow, so security never becomes a deployment blocker at the last minute."

**Common Follow-Up Questions:**
- What is SAST vs DAST? → SAST: static code analysis; DAST: testing running application
- What is a security champion? → Developer embedded in team responsible for security awareness and practices
- What tools do you use for DevSecOps? → GitLeaks, Semgrep, Trivy, Checkov, Falco, OWASP ZAP

---

### Q122. How do you secure CI/CD pipelines?

**Simple Interview Answer:**
1. **Secrets management:** Use OIDC/short-lived tokens instead of long-lived credentials. Store secrets in CI/CD secret store, never in code.
2. **Branch protection:** Protected branches require PR review before merge.
3. **Least privilege:** CI/CD runner has only the permissions needed for that specific pipeline.
4. **Image signing:** Sign Docker images with Cosign; verify signature before deployment.
5. **Pipeline as code:** Store pipeline config in Git — reviewable, auditable.
6. **Audit logging:** Every pipeline run logged with who triggered it and what it did.
7. **Dependency pinning:** Pin action versions in GitHub Actions to prevent supply chain attacks.

**Real-Time Example:**
```yaml
# GitHub Actions security practices
jobs:
  deploy:
    permissions:
      id-token: write   # only what's needed
      contents: read
    steps:
    # Pin actions to specific SHA (not @v1 - could be tampered)
    - uses: actions/checkout@b4ffde65f46336ab88eb53be808477a3936bae11
    
    # OIDC auth - no long-lived credentials
    - uses: aws-actions/configure-aws-credentials@e3dd6a429d7300a6a4c196c26e071d42e0343502
      with:
        role-to-assume: arn:aws:iam::123:role/github-deploy-role
```

**Key Points to Remember:**
- Never store secrets in `.github/workflows` files
- Pin action versions to SHAs for supply chain security
- OIDC: no long-lived tokens (game changer for security)
- Separate roles per environment: deploy-dev-role ≠ deploy-prod-role
- Require human approval before production deploy
- Signed commits: enforce GPG-signed commits for protected branches

**Best Interview Line:**
"A compromised CI/CD pipeline is the most dangerous attack vector in modern DevOps — it has access to your production cluster, your secrets, and your customers' data."

**Common Follow-Up Questions:**
- What is supply chain attack in CI/CD? → Malicious dependency or action injected into build pipeline
- What is Cosign? → Tool to sign and verify container images — ensures image wasn't tampered after build
- What is SLSA? → Supply chain Levels for Software Artifacts — framework for securing build pipelines

---

### Q123. How do you secure Kubernetes cluster?

**Simple Interview Answer:**
Multi-layer approach:
1. **API server:** Enable audit logging, use OIDC for authentication, rotate certificates
2. **RBAC:** Least-privilege roles for all users and service accounts
3. **Network Policy:** Control pod-to-pod traffic
4. **Pod Security:** Prevent privileged containers, root user, host network access
5. **Secrets:** Encrypt etcd at rest, use External Secrets Operator
6. **Node security:** Use private subnets, security groups, keep node AMI updated
7. **Runtime security:** Falco for anomaly detection
8. **Image security:** Only allow signed images from trusted registries

**Real-Time Example:**
EKS security hardening:
```
- EKS API endpoint: private only (no public endpoint)
- Node groups: private subnets, no public IPs
- RBAC: developers have read-only in prod, full access in dev
- Network Policy: each service only talks to what it needs
- OPA Gatekeeper: admission controller blocks privileged pods
- ECR: only allow images from your account's ECR
- GuardDuty: enabled with EKS protection
- CloudTrail: all K8s API calls logged
```

**Key Points to Remember:**
- CIS Kubernetes Benchmark: industry standard security checklist
- OPA Gatekeeper / Kyverno: policy enforcement (admission controller)
- PSA (Pod Security Admission): built-in K8s pod security enforcement
- Node Not Ready or compromised: immediately drain and replace
- etcd encryption: must be enabled for secrets at rest in K8s
- Regular CVE patching: EKS managed nodes make this easier

**Best Interview Line:**
"Kubernetes security has no single silver bullet — it requires every layer from the API server access policy down to the runtime behavior of each container to be configured correctly and continuously monitored."

**Common Follow-Up Questions:**
- What is OPA Gatekeeper? → Kubernetes admission controller that enforces custom policies using Rego language
- What is Kyverno? → Kubernetes-native policy engine — easier to write than OPA Rego
- What is the CIS Kubernetes Benchmark? → Security best practices from Center for Internet Security — used for hardening

---

### Q124. What is network policy in Kubernetes?

**Simple Interview Answer:**
Kubernetes Network Policy is a resource that defines which pods are allowed to communicate with which other pods or external endpoints. By default, all pods can talk to all pods in a cluster. Network Policies implement a whitelist — you specify allowed traffic; everything else is denied. You need a CNI plugin that supports Network Policy (Calico, Cilium, or AWS VPC CNI with Network Policy).

**Real-Time Example:**
```yaml
# Only allow frontend pods to call api-service on port 8080
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-service-policy
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: api-service
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: frontend
    ports:
    - protocol: TCP
      port: 8080
```
Result: Database pods, monitoring pods, and other services cannot reach api-service. Only frontend can.

**Key Points to Remember:**
- Default: all pods can talk to all pods (no isolation)
- Network Policy: whitelist rules — allow specific traffic only
- Requires CNI support: Calico, Cilium (not all CNIs support it)
- AWS EKS: use VPC CNI with Network Policy support (re:Invent 2023 feature)
- Ingress and Egress policies are separate
- Empty podSelector: applies to all pods in namespace
- Start with deny-all, then add specific allows (defense in depth)

**Best Interview Line:**
"Network Policy turns a flat, all-can-talk cluster into a micro-segmented environment where each service only communicates with exactly what it needs — dramatically reducing blast radius if a pod is compromised."

**Common Follow-Up Questions:**
- What happens without network policy? → All pods in cluster can reach all other pods (noisy neighbor, lateral movement risk)
- What is Calico? → CNI plugin with full network policy support and additional features
- What is Cilium? → eBPF-based CNI with advanced network policy, observability, and service mesh features

---

### Q125. How do you manage secrets securely?

(See also Q17 and Q93 for AWS and GitOps context)

**Simple Interview Answer:**
Secret management follows these principles: store encrypted (KMS), access via IAM/RBAC (least privilege), rotate automatically, audit every access, never store in code or config files. Tools: AWS Secrets Manager, HashiCorp Vault. In Kubernetes: External Secrets Operator syncs from Secrets Manager to K8s Secrets. Detect leaks with GitLeaks in CI/CD.

**Real-Time Example:**
Full secrets management workflow:
```
1. Secret created in AWS Secrets Manager (encrypted with KMS)
2. IAM policy: only specific IAM role can GetSecretValue
3. IRSA: K8s service account bound to IAM role
4. External Secrets Operator: creates K8s Secret from SM value
5. Pod mounts K8s Secret as env var
6. Secret rotated in SM every 90 days → ESO auto-syncs new value
7. CloudTrail: every GetSecretValue call logged → anomaly alerts
8. GitLeaks in CI: detect if developer accidentally committed a secret
```

**Key Points to Remember:**
- Never: hardcoded secrets in code, Dockerfiles, values.yaml, or environment variables in plaintext
- Always: encrypted storage + IAM access control + rotation + audit
- Rotation: AWS Secrets Manager can auto-rotate RDS, Redshift, and custom secrets
- Break-glass: documented emergency access procedure with extra audit
- Secret scanning: GitLeaks in pre-commit hooks + CI pipeline
- Principle of least privilege: each pod has access only to its own secrets

**Best Interview Line:**
"A secret is only a secret if three things are true: it is encrypted, access is controlled, and every time it is accessed, there is an audit log — anything less is a compliance violation waiting to become a breach."

**Common Follow-Up Questions:**
- What happens if a secret is accessed by the wrong service? → CloudTrail alert → investigate → rotate secret
- How do you handle third-party API keys? → Store in Secrets Manager, rotate if possible, alert on unusual usage
- What is HashiCorp Vault? → Enterprise-grade secret management with dynamic secrets, fine-grained policies, and audit trails

---

### Q126. How do you scan Terraform code?

**Simple Interview Answer:**
Terraform IaC scanning checks for security misconfigurations before infrastructure is provisioned. Tools:
- **Checkov:** Scans Terraform, CloudFormation, Kubernetes YAML — 1000+ built-in policies
- **tfsec:** Terraform-specific scanner, very fast
- **Terrascan:** Multi-cloud IaC scanner
Run in CI/CD on every PR — fail the build if critical security issues are found.

**Real-Time Example:**
```bash
# In CI pipeline
checkov -d terraform/ \
  --check CKV_AWS_* \           # AWS-specific checks
  --soft-fail-on MEDIUM \        # warn on medium, fail on high/critical
  --output cli

# Checkov output example:
# FAILED: CKV_AWS_21 "Ensure S3 bucket has versioning enabled"
# File: terraform/s3.tf:12
# CKV_AWS_40 "Ensure IAM policies are attached to groups not users"
# ...
# Passed: 45, Failed: 3, Skipped: 2
```

Common checks: S3 bucket not public, MFA delete enabled, encryption at rest, security groups not open to 0.0.0.0/0, IAM policies not too permissive, CloudTrail enabled, GuardDuty enabled, KMS key rotation.

**Key Points to Remember:**
- Run Checkov/tfsec in CI — same as unit tests, but for security
- Fail build on HIGH/CRITICAL, warn on MEDIUM
- Suppress with justification: `# checkov:skip=CKV_AWS_21:No versioning needed for this bucket - contains public assets`
- Custom policies: write your own Rego policies for org-specific rules
- Pre-commit hook: `checkov` locally before committing
- Keep scanner up to date: new CVE checks added regularly

**Best Interview Line:**
"Checkov in the CI pipeline is the security review that catches 'accidentally open S3 bucket to the internet' before it ever gets applied to AWS — far cheaper than finding it after an audit or breach."

**Common Follow-Up Questions:**
- What is Checkov? → Open-source IaC scanner by Bridgecrew (now Palo Alto) — checks against 1000+ policies
- What is tfsec? → Terraform-specific security scanner, very fast, written in Go
- Can you write custom Checkov policies? → Yes, using Python or YAML-based custom checks

---

### Q127. How do you handle vulnerability findings?

**Simple Interview Answer:**
Process: 1) **Triage** — assess severity (CRITICAL, HIGH, MEDIUM) and exploitability. CRITICAL: fix immediately. HIGH: fix in current sprint. 2) **Prioritize** — consider CVSS score AND actual exploitability (internet-facing vs internal-only). 3) **Fix** — update dependency, upgrade base image, apply patch. 4) **Verify** — re-scan to confirm fixed. 5) **Track** — vulnerability management system (DefectDojo, Jira Security). 6) **Suppress false positives** — with documented justification.

**Real-Time Example:**
Trivy scan finds: `openssl CVE-2023-xxxx CRITICAL` in payment-service image.
```
1. Check: Is this actually exploitable in our context?
2. Fix: Update base image FROM python:3.11-slim to python:3.11.8-slim (includes patched openssl)
3. Rebuild + re-scan: vulnerability gone
4. Deploy patched image to staging → prod
5. Track: close ticket in Jira with fix commit hash
6. Prevent: update base image version in CI policy check
Timeline: CRITICAL = fix within 24 hours
```

**Key Points to Remember:**
- CVSS score is not enough — consider actual exploitability
- CVE policy: CRITICAL < 24h, HIGH < 1 week, MEDIUM < 1 month
- Not all CVEs are in exploitable code paths
- Maintain a vulnerability management tracking system
- Some CVEs have no fix available — document and monitor
- Fintech: regulatory requirement to track and fix CVEs within defined SLAs

**Best Interview Line:**
"Not all vulnerabilities are equal — a CRITICAL CVE in an internal-only library with no network exposure is very different from the same CVE in your public API, and triaging them correctly prevents wasted effort and sets the right priorities."

**Common Follow-Up Questions:**
- What is CVSS score? → Common Vulnerability Scoring System — 0-10 scale for severity
- What is DefectDojo? → Open-source vulnerability management tool for tracking findings
- What is a zero-day? → A CVE with no fix available — requires mitigating controls

---

### Q128. How do you rotate secrets?

**Simple Interview Answer:**
Secret rotation replaces a secret with a new value on a schedule or on demand — critical for security. AWS Secrets Manager supports automatic rotation using Lambda functions. For DB passwords: Secrets Manager rotates the password in both the DB and the secret simultaneously. Applications using the Secrets Manager SDK automatically get the new value.

**Real-Time Example:**
```
AWS Secrets Manager auto-rotation for RDS:
1. Schedule: rotate every 90 days
2. Rotation Lambda: 
   - Generate new password
   - Update RDS user password
   - Update Secrets Manager secret value
   - Test the new credentials
3. Apps using GetSecretValue SDK: get new password on next call
4. External Secrets Operator: detects new version → updates K8s Secret
5. Pods: if env var is mounted from K8s Secret, need restart to pick up new value
   (or use volume mount — auto-reloads without restart)

Manual rotation trigger: aws secretsmanager rotate-secret --secret-id /prod/rds/password
```

**Key Points to Remember:**
- Rotation schedule: 90 days for passwords, 30 days for API keys
- AWS SM rotation: uses Lambda function for custom rotation logic
- Apps must use SM SDK (not cached env vars) to benefit from rotation
- Volume mount secrets: reload without pod restart; env var secrets: need pod restart
- API key rotation: create new → update SM → deploy new → revoke old (never instant swap)
- CloudTrail: audit when secrets were rotated and by whom

**Best Interview Line:**
"Secrets that are never rotated are not secrets — they are just delayed breaches waiting to happen. Automated rotation removes the human failure mode entirely."

**Common Follow-Up Questions:**
- What is the challenge with secret rotation and Kubernetes? → Pods with env vars need restart; volume-mounted secrets reload automatically
- How do you test secret rotation? → Test in non-prod with Secrets Manager rotation Lambda first
- What happens if rotation fails? → SM marks rotation as failed, retries; old secret remains valid

---

### Q129. How do you implement least privilege IAM?

**Simple Interview Answer:**
Least privilege = give only the exact permissions needed, nothing more. Process: 1) Start with no permissions. 2) Identify what the service/user actually needs. 3) Write a specific policy. 4) Review with IAM Access Analyzer. 5) Audit regularly and remove unused permissions.

**Real-Time Example:**
Bad: Attach `AdministratorAccess` to an EC2 instance because "it makes things work."

Good: EKS pod (payment-service) needs to:
- Read from S3 bucket `payment-receipts`
- Get secret from Secrets Manager `/prod/payment/db`
- Send messages to SQS queue `payment-notifications`

IAM policy (exactly what it needs):
```json
{
  "Statement": [
    {"Effect": "Allow", "Action": "s3:GetObject", "Resource": "arn:aws:s3:::payment-receipts/*"},
    {"Effect": "Allow", "Action": "secretsmanager:GetSecretValue", "Resource": "arn:aws:secretsmanager:*:*:secret:/prod/payment/*"},
    {"Effect": "Allow", "Action": "sqs:SendMessage", "Resource": "arn:aws:sqs:*:*:payment-notifications"}
  ]
}
```

**Key Points to Remember:**
- Start restrictive, expand only when needed
- Never use `*` in resource ARN for production critical services
- IAM Access Analyzer: detects overly permissive policies and external access
- Permission boundaries: limit max permissions for a role (useful for delegated admin)
- Regular access review: remove permissions not used in 90 days
- IRSA in EKS: pod-level IAM, not node-level (much more granular)

**Best Interview Line:**
"Least privilege IAM is not about making things difficult — it is about ensuring that a compromised application can only access exactly what it owns, limiting the blast radius of any security incident."

**Common Follow-Up Questions:**
- What is IAM Access Analyzer? → AWS service that identifies policies granting external access or unused permissions
- What is permission boundary? → IAM policy that sets the maximum permissions an entity can have (even if inline policy allows more)
- What is Service Control Policy (SCP)? → Organization-level policy that restricts what IAM policies can allow across AWS accounts

---

### Q130. How do you secure S3 buckets?

**Simple Interview Answer:**
1. **Block public access:** Enable S3 Block Public Access settings — prevents any public policy or ACL (account-level and bucket-level)
2. **Bucket policy:** Allow only specific IAM roles/services to access
3. **Encryption at rest:** SSE-S3 (default) or SSE-KMS (for audit and key control)
4. **Versioning:** Enable to protect against accidental deletion/overwrite
5. **MFA Delete:** Require MFA to permanently delete object versions
6. **Access logging:** Enable S3 access logs to another bucket
7. **CloudTrail:** Track all S3 API calls

**Real-Time Example:**
Secure S3 bucket for customer financial documents:
```json
# Bucket policy: only payment-service IAM role can access
{
  "Effect": "Deny",
  "Principal": "*",
  "Action": "s3:*",
  "Resource": "arn:aws:s3:::customer-documents/*",
  "Condition": {
    "StringNotEquals": {
      "aws:PrincipalArn": "arn:aws:iam::123456789:role/payment-service-role"
    }
  }
}
```
+ Block Public Access: ON
+ SSE-KMS: customer-managed KMS key
+ Versioning: ON, MFA Delete: ON
+ S3 access logs → separate audit bucket

**Key Points to Remember:**
- Block Public Access is account-level and bucket-level — enable both
- Never enable public access unless explicitly needed (static website)
- Presigned URLs: secure temporary access without making bucket public
- S3 Bucket Policy: controls access; ACLs are legacy — use policies
- GuardDuty S3 Protection: detects unusual S3 access patterns
- Enable S3 Intelligent-Tiering only after verifying data classification

**Best Interview Line:**
"A public S3 bucket with customer data is one of the most common causes of data breaches — Block Public Access as a default, then use IAM policies and presigned URLs for any legitimate access."

**Common Follow-Up Questions:**
- What is a presigned URL? → Temporary URL with access credentials embedded — expires after set duration
- How do you audit S3 access? → S3 server access logs + CloudTrail data events
- What is S3 Object Lock? → WORM (Write Once Read Many) — compliance requirement for immutable records

---

### Q131. How do you use WAF?

**Simple Interview Answer:**
AWS WAF (Web Application Firewall) protects web applications from common attacks like SQL injection, XSS, and DDoS at Layer 7. It is attached to CloudFront, ALB, or API Gateway. WAF evaluates HTTP requests against configured rules and either allows, blocks, or counts them. Use managed rule groups (AWS or marketplace) for common protection, and create custom rules for specific threats.

**Real-Time Example:**
For a fintech payment API:
```
WAF attached to ALB:
Rules (evaluated in order):
1. AWS Managed: AWSManagedRulesCommonRuleSet → blocks SQL injection, XSS
2. AWS Managed: AWSManagedRulesKnownBadInputsRuleSet → known malicious patterns
3. Custom: Rate limiting → if IP makes > 1000 req/5 min → block for 5 min
4. Custom: Geo-restriction → allow only from approved countries
5. Custom: Block requests without specific header (X-API-Key validation at WAF level)

WAF logs → S3/CloudWatch → Kibana for analysis
```

**Key Points to Remember:**
- WAF = Layer 7 protection (HTTP-aware)
- Attach to: CloudFront (global), ALB (regional), API Gateway
- AWS Managed Rules: pre-built rule groups, updated by AWS
- Custom rules: your specific requirements (rate limiting, geo, IP blocking)
- Count mode: test rules before blocking (see impact without breaking anything)
- WAF logs: full request detail for security analysis
- Shield Advanced: DDoS protection at Layer 3/4 (separate from WAF)

**Best Interview Line:**
"WAF is the first line of defense for any public-facing API — blocking SQL injection, XSS, and rate-limiting abuse attempts at the edge, before malicious requests ever reach application code."

**Common Follow-Up Questions:**
- What is the difference between WAF and Shield? → WAF: Layer 7 (application); Shield: Layer 3/4 (network DDoS)
- What is a WAF rule group? → Collection of related rules bundled together (AWS Managed or custom)
- How do you tune WAF rules to reduce false positives? → Use count mode first, analyze logs, then switch to block

---

## SECTION 11: LINUX / SCRIPTING QUESTIONS

---

### Q132. How do you check CPU and memory usage in Linux?

**Simple Interview Answer:**
```bash
# CPU usage
top               # real-time, interactive
htop              # better UI, interactive
mpstat -P ALL 1   # per-CPU stats every 1 second
vmstat 1 5        # CPU + memory summary every 1 second
sar -u 1 5        # historical CPU stats

# Memory usage
free -h           # human-readable RAM + swap summary
cat /proc/meminfo # detailed memory info
vmstat -s         # memory statistics
top               # shows memory per process (VIRT, RES, SHR)

# Combined: system overview
uptime            # load average (1, 5, 15 min)
```

**Real-Time Example:**
Alert: high CPU on production server.
```bash
# 1. Check overall CPU
top  # press P to sort by CPU usage
# Found: process 'java' using 95% CPU

# 2. Check which thread
top -H -p <pid>  # thread-level CPU for specific PID

# 3. Check load average
uptime
# load average: 15.20, 12.50, 8.30 → high, but how many cores?
nproc  # 8 cores → load 15 on 8 cores → system is overloaded

# 4. Check memory
free -h
#        total  used   free  available
# Mem:   15.5G  14.2G  300M  800M   ← memory pressure
```

**Key Points to Remember:**
- Load average: should be below CPU core count for healthy system
- `free` columns: `available` is actual free memory (includes reclaimable cache)
- `top` sorting: P = CPU, M = memory
- High load but low CPU usage = I/O wait (`wa` column in top)
- Memory pressure: when available < 10% of total → potential OOM issues
- `iostat -x 1`: check disk I/O if I/O wait is high

**Best Interview Line:**
"The three numbers in `uptime` tell you a system's health trend — if load is rising over the 1, 5, 15 minute windows, the system is getting progressively more stressed."

**Common Follow-Up Questions:**
- What is I/O wait? → CPU time spent waiting for disk I/O to complete — high wait = disk bottleneck
- What is swap usage high mean? → System ran out of RAM, using disk as RAM — very slow
- What is `sar`? → System Activity Reporter — historical performance data collection and reporting

---

### Q133. How do you check disk usage?

**Simple Interview Answer:**
```bash
# Disk space usage per filesystem
df -h              # human-readable, all filesystems
df -h /var/log     # specific directory's filesystem

# Directory/file sizes
du -sh /var/log    # total size of directory
du -sh /var/log/*  # size of each subdirectory
du -sh /* 2>/dev/null | sort -h  # find largest directories
du -h --max-depth=2 /var | sort -rh | head -20  # top 20 largest

# Find large files
find /var/log -size +100M -ls  # files larger than 100MB
find / -type f -size +1G 2>/dev/null  # files > 1GB on whole system
```

**Real-Time Example:**
Alert: disk 95% full on production server.
```bash
df -h
# /dev/xvda1  50G  47.5G  2.5G  95% /

du -sh /var/log/*  | sort -rh | head -5
# 8.2G  /var/log/containers  ← CULPRIT

ls -lht /var/log/containers/ | head -10
# Found: several services logging at DEBUG level, filling up disk fast

# Immediate: Remove old logs
find /var/log/containers -mtime +7 -name "*.log" -delete

# Fix: Add log rotation, change log level to INFO
```

**Key Points to Remember:**
- `df -h`: filesystem level (how full is the partition)
- `du -sh`: directory/file level (what is using the space)
- Use `sort -rh` to find largest items first
- Watch for inode exhaustion: `df -i` — too many small files can exhaust inodes even with free space
- Kubernetes: /var/log/containers grows fast without log rotation
- Set up `df` monitoring alert: alert at 80%, critical at 90%

**Best Interview Line:**
"When a disk fills up, `df` tells you which filesystem, `du` tells you which directory, and `find` tells you which specific files — three commands that resolve 95% of disk issues."

**Common Follow-Up Questions:**
- What is inode exhaustion? → Running out of file system inodes (metadata slots) — can't create new files even with free space
- How do you check inode usage? → `df -i` shows inode utilization per filesystem
- What is log rotation? → System that archives/compresses/deletes old log files — configured via `/etc/logrotate.conf`

---

### Q134. How do you check running processes?

**Simple Interview Answer:**
```bash
# All processes
ps aux           # all processes, user + CPU + memory info
ps aux | grep nginx  # find specific process

# Process tree
pstree -p        # tree view with PIDs
ps auxf          # forest view in ps

# Real-time
top              # interactive
htop             # better interactive

# By PID
ps -p 1234 -o pid,ppid,cmd,%cpu,%mem
cat /proc/1234/status  # detailed process info

# Find by name
pgrep -la nginx  # PIDs of all nginx processes
pidof nginx      # just the PID
```

**Real-Time Example:**
Production: service not responding. Is it running?
```bash
ps aux | grep payment-service
# If not found: service crashed
systemctl status payment-service  # check systemd service
journalctl -u payment-service -n 50  # last 50 log lines

# If found but not responding:
ps aux | grep payment-service
# payment-service has high CPU and many zombie processes
# Check: strace -p <pid>  → see what system calls it's making
# Or: lsof -p <pid>  → see open files and connections
```

**Key Points to Remember:**
- `ps aux`: snapshot; `top/htop`: live view
- Columns: USER, PID, %CPU, %MEM, VSZ (virtual), RSS (physical), STAT, COMMAND
- Process states: R (running), S (sleeping), D (uninterruptible IO), Z (zombie), T (stopped)
- Zombie process: completed but parent not reaped — shows as Z in ps
- `kill -9 PID`: force kill (SIGKILL); `kill PID`: graceful kill (SIGTERM)
- `nice` and `renice`: adjust process priority

**Best Interview Line:**
"Knowing what's running and what's using resources is the foundation of Linux troubleshooting — `ps aux` sorted by CPU or memory is usually my first command in any performance investigation."

**Common Follow-Up Questions:**
- What is a zombie process? → Process that completed but its parent hasn't called wait() — doesn't use resources but takes a PID slot
- What is `kill -9` vs `kill -15`? → SIGKILL (-9): immediate force kill; SIGTERM (-15): graceful shutdown request
- How do you kill all processes of a user? → `pkill -u username` or `killall -u username`

---

### Q135. How do you check open ports?

**Simple Interview Answer:**
```bash
# Check listening ports (modern, preferred)
ss -tlnp          # TCP listening ports with process names
ss -ulnp          # UDP listening ports
ss -tlnp | grep :8080  # check specific port

# Traditional netstat (older systems)
netstat -tlnp     # same as ss -tlnp

# Check if specific port is in use
ss -tlnp | grep ':80'
lsof -i :80       # which process is using port 80

# External: check if port is accessible from outside
nmap -p 80 hostname
telnet hostname 80
curl -v telnet://hostname:80
```

**Real-Time Example:**
Application not starting: "port already in use" error.
```bash
ss -tlnp | grep ':8080'
# LISTEN  0  128  *:8080  *:*  users:(("old-app",pid=1234,fd=6))

# Another instance of old-app is running on the same port
kill 1234  # or systemctl stop old-app
# Now start the new app
```

**Key Points to Remember:**
- `ss` is modern replacement for netstat
- `-t`: TCP, `-u`: UDP, `-l`: listening, `-n`: numeric, `-p`: process info
- `lsof -i :PORT`: find which process uses a port
- Port 0-1023: privileged ports (need root)
- `nmap`: scan ports on remote hosts (network scanning)
- Security: `ss -tlnp` shows what is listening — unexpected ports = security concern

**Best Interview Line:**
"Checking open ports is both a troubleshooting tool and a security audit — anything listening that should not be tells you either an application is misconfigured or something malicious is running."

**Common Follow-Up Questions:**
- What is the difference between `ss` and `netstat`? → `ss` uses kernel socket API directly (faster, more info); `netstat` reads /proc/net files (deprecated)
- How do you find what is listening on all ports? → `ss -tlnp | awk '{print $4,$6}'`
- What is `lsof`? → List Open Files — shows all open files including network sockets

---

### Q136. How do you troubleshoot a service not running?

**Simple Interview Answer:**
```bash
# 1. Check status
systemctl status nginx

# 2. Check logs
journalctl -u nginx -n 50 --no-pager
journalctl -u nginx --since "10 minutes ago"

# 3. Start/restart
systemctl start nginx
systemctl restart nginx

# 4. Check config errors
nginx -t    # test nginx config before restarting
# or: service-specific config test

# 5. Check port conflicts
ss -tlnp | grep :80  # is something else on port 80?

# 6. Check dependencies
systemctl list-dependencies nginx

# 7. Check disk and memory
df -h   # disk full?
free -h  # memory exhausted?
```

**Real-Time Example:**
`nginx` service failed to start after deploy.
```bash
systemctl status nginx
# Active: failed (Result: exit-code)

journalctl -u nginx -n 20
# nginx: [emerg] invalid parameter "worker_processses" in /etc/nginx/nginx.conf:2

# Root cause: typo in config file (processses vs processes)
# Fix the config, then:
nginx -t  # verify config is valid
systemctl start nginx
systemctl status nginx  # Active: running ✓
```

**Key Points to Remember:**
- Always check `journalctl -u service -n 50` for startup errors
- Check config syntax before restart (nginx -t, apache2ctl configtest)
- Common causes: bad config, port in use, permissions, missing dependency, full disk
- `systemctl enable`: auto-start on boot; `systemctl disable`: don't start on boot
- `ExecStart` command in service file: must be absolute path
- After fixing: `systemctl daemon-reload` if you modified service files

**Best Interview Line:**
"When a service fails to start, it always tells you why in the logs — `journalctl -u service -n 50` gives me the startup failure reason in under 30 seconds."

**Common Follow-Up Questions:**
- What is `systemctl daemon-reload`? → Reload systemd manager configuration after editing service files
- How do you check service auto-start? → `systemctl is-enabled service-name`
- What is the difference between service restart and reload? → Restart: stop + start; Reload: reload config without stopping (SIGHUP)

---

### Q137. What is systemd?

**Simple Interview Answer:**
systemd is the init system and service manager for modern Linux. It is the first process (PID 1) that starts when the OS boots. It manages: service startup and ordering, service dependencies, socket activation, logging (journald), cgroups for resource management, and more. It replaced the older SysV init and Upstart systems.

**Real-Time Example:**
```bash
# systemd manages services via unit files
cat /etc/systemd/system/payment-service.service
# [Unit]
# Description=Payment Service
# After=network.target postgresql.service
# Requires=postgresql.service
#
# [Service]
# ExecStart=/usr/bin/python3 /app/payment.py
# Restart=on-failure
# RestartSec=5
# User=appuser
#
# [Install]
# WantedBy=multi-user.target

# Manage the service
systemctl start|stop|restart|reload|status payment-service
systemctl enable payment-service  # auto-start on boot
```

**Key Points to Remember:**
- PID 1: first process, parent of all others, never dies
- Unit files: describe services, mounts, timers, sockets
- `Restart=on-failure`: auto-restart if service crashes
- Journal: `journalctl` — centralized log for all systemd services
- Targets: groupings of units (like old runlevels)
- `systemctl list-units --failed`: see all failed units

**Best Interview Line:**
"systemd is the backbone of Linux service management — understanding unit files and journalctl is essential for any DevOps engineer managing Linux systems in production."

**Common Follow-Up Questions:**
- What is a systemd timer? → Replacement for cron jobs — more features, better logging
- How do you list all services? → `systemctl list-units --type=service`
- What is `systemd-analyze blame`? → Shows how long each service took to start at boot

---

### Q138. How do you check logs using journalctl?

**Simple Interview Answer:**
```bash
# All logs
journalctl

# Specific service
journalctl -u nginx
journalctl -u nginx -n 100        # last 100 lines
journalctl -u nginx -f            # follow (like tail -f)

# Time filters
journalctl --since "2024-01-15 10:00:00"
journalctl --since "1 hour ago"
journalctl --since yesterday

# Priority filters
journalctl -p err          # error and above
journalctl -p warning..err # warning and error

# Combine: service + time + follow
journalctl -u payment-service --since "30 min ago" -f

# Boot logs
journalctl -b        # current boot
journalctl -b -1     # previous boot
```

**Real-Time Example:**
Service crashed overnight, need to find why:
```bash
# What time did it crash?
journalctl -u payment-service --since yesterday | grep -i "error\|fail\|critical"
# Found: 2024-01-15 03:47:22 ERROR Connection pool exhausted

# Full context around crash time
journalctl -u payment-service \
  --since "2024-01-15 03:45:00" \
  --until "2024-01-15 03:50:00"
```

**Key Points to Remember:**
- journalctl is the unified log reader for systemd
- `-f` flag: live streaming (like tail -f)
- `-u`: filter by unit (service name)
- `-p`: filter by priority (0=emerg to 7=debug)
- `--output=json`: machine-readable output
- `--disk-usage`: see how much disk journals are using
- `/etc/systemd/journald.conf`: configure retention and disk limits

**Best Interview Line:**
"journalctl replaced the chaos of scattered /var/log files with a unified, queryable, time-indexed log system — I can find any service's error in seconds instead of grepping through dozens of files."

**Common Follow-Up Questions:**
- How do you persist journal logs across reboots? → `mkdir -p /var/log/journal && systemctl restart systemd-journald`
- How do you export journal logs to a file? → `journalctl -u service --since yesterday > service.log`
- What is log forwarding with journald? → `ForwardToSyslog=yes` in journald.conf to send to rsyslog/syslog

---

### Q139. Difference between hard link and soft link.

**Simple Interview Answer:**
- **Hard link:** A directory entry that points directly to the same inode (data blocks) as the original file. Both the original and hard link are equal — deleting one does not affect the other. Limited to same filesystem only. Cannot hard link directories.
- **Soft link (Symbolic link):** A file that contains a path to another file. Like a shortcut in Windows. If the target is deleted, the symlink breaks (dangling symlink). Can cross filesystems and link to directories.

**Real-Time Example:**
```bash
# Hard link
echo "hello" > original.txt
ln original.txt hardlink.txt
ls -li original.txt hardlink.txt  # same inode number!
rm original.txt
cat hardlink.txt  # still works! data not deleted

# Soft link
ln -s /etc/nginx/nginx.conf /home/user/nginx.conf
ls -la /home/user/nginx.conf
# lrwxrwxrwx 1 user user 22 Jan 15 10:00 nginx.conf -> /etc/nginx/nginx.conf

# If original is deleted:
rm /etc/nginx/nginx.conf
cat /home/user/nginx.conf  # Error: No such file or directory (dangling symlink)
```

**Key Points to Remember:**
- Hard link: same inode, same filesystem, cannot link directories
- Soft link: separate inode with path pointer, cross-filesystem, can link directories
- Hard link: survives deletion of original
- Soft link: breaks if original deleted (dangling symlink)
- Common use: `/usr/bin/python` → `/usr/bin/python3.11` (symlink for version management)
- Hard links increase the link count of an inode

**Best Interview Line:**
"Symlinks are the Swiss Army knife of Linux file management — they let you create canonical paths, manage version alternatives, and structure directory layouts without duplicating data."

**Common Follow-Up Questions:**
- How do you find all symlinks in a directory? → `find /path -type l`
- What is a dangling symlink? → Symlink pointing to a deleted or non-existent target
- What is `readlink`? → Shows the target of a symlink: `readlink -f /usr/bin/python`

---

### Q140. How do you write a shell script for log cleanup?

**Simple Interview Answer:**
```bash
#!/bin/bash
# Script: cleanup_logs.sh
# Purpose: Delete log files older than N days

LOG_DIR="/var/log/app"
RETENTION_DAYS=30
LOG_FILE="/var/log/cleanup.log"

echo "$(date): Starting log cleanup in ${LOG_DIR}" >> "${LOG_FILE}"

# Find and delete files older than 30 days
find "${LOG_DIR}" -type f -name "*.log" -mtime +${RETENTION_DAYS} -print -delete \
  >> "${LOG_FILE}" 2>&1

# Compress files between 7 and 30 days old
find "${LOG_DIR}" -type f -name "*.log" -mtime +7 -mtime -${RETENTION_DAYS} \
  ! -name "*.gz" -exec gzip {} \;

DELETED_COUNT=$(find "${LOG_DIR}" -name "*.log" -mtime +${RETENTION_DAYS} | wc -l)
echo "$(date): Cleanup complete. Disk usage: $(df -h ${LOG_DIR} | tail -1)" >> "${LOG_FILE}"
```

```bash
# Schedule via cron
# crontab -e
0 2 * * * /opt/scripts/cleanup_logs.sh  # run at 2 AM daily
```

**Real-Time Example:**
Before: /var/log/app growing to 50GB, server alerts every week.
After: cron job runs cleanup_logs.sh nightly → keeps only 30 days → stable at 5GB.

**Key Points to Remember:**
- Always test with `-print` before adding `-delete`
- Use absolute paths in scripts (especially for cron)
- Log the cleanup activity for audit trail
- Compress before deleting: `gzip` older logs saves 80% space
- Error handling: `set -e` (exit on error) or explicit error checks
- Variables: use `${VAR}` format, quote all variables `"${VAR}"`

**Best Interview Line:**
"A good log cleanup script protects you from disk-full incidents while preserving enough history for incident investigation — finding the balance between retention and disk cost is key."

**Common Follow-Up Questions:**
- What is `find -mtime`? → `-mtime +N`: files last modified more than N days ago; `-mtime -N`: less than N days ago
- How do you run script on boot? → Add to cron with `@reboot`, or create systemd service with After=network.target
- What is `logrotate`? → System tool for log rotation — configured via `/etc/logrotate.d/` — better than manual scripting

---

### Q141. What is cron?

**Simple Interview Answer:**
Cron is the Linux job scheduler that runs commands or scripts at specified times and intervals. You configure cron jobs in a crontab file. Each line has five time fields (minute, hour, day, month, weekday) followed by the command to run.

**Real-Time Example:**
```bash
# Edit crontab
crontab -e

# Crontab format: MIN HOUR DAY MONTH WEEKDAY COMMAND
# ┌──────────── minute (0-59)
# │ ┌────────── hour (0-23)
# │ │ ┌──────── day of month (1-31)
# │ │ │ ┌────── month (1-12)
# │ │ │ │ ┌──── day of week (0-7, 0=Sunday)
# │ │ │ │ │

# Examples:
*/5 * * * *  /opt/scripts/health_check.sh          # every 5 minutes
0 2 * * *    /opt/scripts/cleanup_logs.sh           # 2 AM daily
0 0 * * 0    /opt/scripts/weekly_backup.sh          # midnight Sunday
0 */6 * * *  /opt/scripts/sync_config.sh            # every 6 hours
30 8 1 * *   /opt/scripts/monthly_report.sh         # 8:30 AM first of month

# List current user's crontab
crontab -l
```

**Key Points to Remember:**
- `*/N` = every N units (*/5 = every 5 minutes)
- `@reboot` = run once at startup
- `@daily` = `0 0 * * *` (midnight every day)
- Cron output: sent to local mail unless redirected to file
- Cron environment: minimal PATH — always use full paths in cron scripts
- `MAILTO=""` in crontab: suppress email output
- Systemd timers: more powerful alternative (logs visible in journalctl)

**Best Interview Line:**
"Cron is the heartbeat of Linux automation — from log cleanup at 2 AM to backup at midnight, it is the silent workhorse that keeps systems healthy without human intervention."

**Common Follow-Up Questions:**
- Where are system cron jobs? → `/etc/cron.d/`, `/etc/cron.daily/`, `/etc/crontab`
- How do you debug a failing cron job? → Redirect output: `script.sh >> /var/log/cron.log 2>&1`
- What is the difference between cron and at? → cron: recurring; at: one-time scheduled execution

---

### Q142. How do you check network connectivity from a Linux server?

**Simple Interview Answer:**
```bash
# Basic connectivity
ping google.com -c 4          # test ICMP connectivity
ping -c 4 10.0.1.5             # ping private IP

# DNS resolution
nslookup database.example.com
dig database.example.com
host database.example.com

# TCP port connectivity
telnet db.example.com 5432    # test if port is open
nc -zv db.example.com 5432    # netcat, better than telnet
curl -v http://api.example.com/health  # HTTP connectivity test

# Trace route
traceroute db.example.com     # see network hops
mtr db.example.com            # continuous traceroute (better)

# From pod to external:
kubectl exec -it pod/name -- nc -zv rds.amazonaws.com 5432
```

**Real-Time Example:**
Pod cannot connect to RDS:
```bash
kubectl exec -it payment-pod -- sh

# 1. Can we resolve DNS?
nslookup prod-db.xxx.rds.amazonaws.com
# OK → DNS works

# 2. Can we reach port 5432?
nc -zv prod-db.xxx.rds.amazonaws.com 5432
# Connection refused → security group blocking port 5432

# Root cause: EKS worker node security group not in RDS security group's inbound rules
# Fix: add EKS node SG to RDS SG inbound rule on port 5432
```

**Key Points to Remember:**
- `ping`: tests ICMP (may be blocked by security groups/firewalls)
- `nc -zv host port`: tests TCP connectivity without sending data
- `curl`: tests HTTP/HTTPS endpoints with full response
- `dig`: more detailed DNS lookup than nslookup
- `traceroute/mtr`: find where network packets are dropping
- Common issue: DNS resolves but port blocked → security group or NACL

**Best Interview Line:**
"Troubleshooting network issues follows the same OSI model top-to-bottom: DNS first, then IP routing, then TCP port, then application protocol — each step narrows down the problem."

**Common Follow-Up Questions:**
- What is the difference between `ping` and `nc`? → Ping tests ICMP; nc tests TCP/UDP port
- How do you trace DNS resolution? → `dig +trace domain.com` shows full DNS resolution path
- How do you check MTU issues? → `ping -M do -s 1472 host` (test with large packet, no fragmentation)

---

### Q143. What is curl used for?

**Simple Interview Answer:**
`curl` is a command-line tool to transfer data using various protocols (HTTP, HTTPS, FTP, etc.). In DevOps it is used to test HTTP endpoints, APIs, health checks, and troubleshoot web services. It shows response codes, headers, timings, and body — everything needed to debug HTTP issues.

**Real-Time Example:**
```bash
# Test API endpoint
curl -I https://api.example.com/health    # headers only
curl -v https://api.example.com/health    # verbose: request + response
curl -o /dev/null -s -w "%{http_code}" https://api.example.com/  # just status code

# POST with JSON
curl -X POST https://api.example.com/payment \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${TOKEN}" \
  -d '{"amount": 100, "currency": "USD"}' \
  -v

# Test from pod to service
kubectl exec -it pod/payment -- curl http://user-service:8080/health

# Timing breakdown
curl -w "\nDNS: %{time_namelookup}s\nConnect: %{time_connect}s\nSSL: %{time_appconnect}s\nTotal: %{time_total}s\n" \
  -o /dev/null -s https://api.example.com
```

**Key Points to Remember:**
- `-v`: verbose (shows request headers, SSL handshake, response)
- `-I` or `--head`: only fetch headers (no body)
- `-X POST`: specify HTTP method
- `-H "Header: Value"`: add request header
- `-d` or `--data`: request body
- `-w` flag: format output with timing info
- `-k` or `--insecure`: skip SSL cert verification (for testing only)
- `--resolve`: override DNS for testing

**Best Interview Line:**
"curl is the Swiss Army knife of HTTP debugging — with the right flags, it shows you exactly what request was sent, what response came back, and how long each phase took."

**Common Follow-Up Questions:**
- How do you test an HTTPS endpoint with a self-signed cert? → `curl -k` (insecure) or `--cacert /path/to/ca.crt`
- How do you follow redirects with curl? → `curl -L https://example.com` (follow 301/302)
- What is `httpie`? → More user-friendly alternative to curl: `http GET api.example.com/health`

---

### Q144. What is netstat or ss?

**Simple Interview Answer:**
`netstat` and `ss` both show network socket information: active connections, listening ports, routing tables, interface statistics. `ss` is the modern replacement for `netstat` — faster (reads from kernel directly), more features, better output.

```bash
# Common ss commands
ss -tlnp     # TCP Listening ports with process Names
ss -tnp      # Established TCP connections
ss -s        # Summary statistics
ss -tn dst :80  # connections to port 80
ss -tn src 10.0.1.5  # connections from specific IP

# Legacy netstat equivalents
netstat -tlnp  # same as ss -tlnp
netstat -an    # all connections
netstat -rn    # routing table
```

**Real-Time Example:**
Service not starting: "address already in use":
```bash
ss -tlnp | grep ':8080'
# LISTEN  0  128  0.0.0.0:8080  0.0.0.0:*  users:(("node",pid=1234,fd=18))

# Another node process is already using port 8080
ps -p 1234 -o cmd
# /usr/bin/node /opt/old-app/server.js

# Kill the old process and start the new one
kill 1234
systemctl start payment-service
```

**Key Points to Remember:**
- `ss` is preferred over `netstat` on modern Linux
- `-t`: TCP, `-u`: UDP, `-l`: listening sockets, `-n`: numeric, `-p`: process
- States: ESTABLISHED, LISTEN, TIME_WAIT, CLOSE_WAIT
- High TIME_WAIT: normal after many short-lived connections; tune with `tcp_tw_reuse`
- High CLOSE_WAIT: app not closing connections properly → code bug
- `ss -tn | wc -l`: count total active connections

**Best Interview Line:**
"ss is the first command I run when someone says 'the service isn't responding' — it immediately shows if the port is listening, if there are active connections, and if something else is using the port."

**Common Follow-Up Questions:**
- What is TIME_WAIT state? → TCP connection fully closed but OS keeps it briefly to handle late packets (harmless)
- What is CLOSE_WAIT? → Remote side closed the connection but local app hasn't closed its side yet — usually a bug
- How do you monitor network connections count over time? → `watch -n 1 ss -tn | wc -l` or Prometheus node_exporter metrics

---

### Q145. How do you handle permission issues?

**Simple Interview Answer:**
Linux permissions are based on user, group, and others (rwx). Troubleshoot:
1. Check current permissions: `ls -la filename`
2. Check who is running the process: `ps aux | grep service`
3. Understand what permission is needed (read/write/execute)
4. Fix with `chmod`, `chown`, or ACLs

```bash
# Check permissions
ls -la /app/config/
# -rw-r--r-- 1 root root 1024 Jan 15 /app/config/database.yaml
# → root owns it, others can only read

# Fix ownership
chown appuser:appgroup /app/config/database.yaml

# Fix permissions
chmod 640 /app/config/database.yaml  # owner: rw, group: r, others: none
chmod +x /app/scripts/start.sh        # add execute for all

# Check as specific user
sudo -u appuser cat /app/config/database.yaml
```

**Real-Time Example:**
Application fails to write to log directory:
```bash
journalctl -u payment-service
# PermissionError: [Errno 13] Permission denied: '/var/log/payment/app.log'

ls -la /var/log/payment/
# drwxr-xr-x 2 root root 4096 Jan 15 /var/log/payment/
# Directory owned by root, app user cannot write

# Fix:
chown appuser:appgroup /var/log/payment/
# or:
chmod 775 /var/log/payment/
```

**Key Points to Remember:**
- r=4, w=2, x=1 → 7=rwx, 6=rw-, 5=r-x, 4=r--
- `chmod 755`: owner all, group+others read+execute (good for dirs)
- `chmod 644`: owner rw, others read (good for config files)
- `chown user:group file`: change ownership
- `chown -R user:group /dir`: recursive ownership change
- ACLs: for more granular control: `setfacl -m u:username:rw file`
- Never `chmod 777` in production — too permissive

**Best Interview Line:**
"Permission issues in production are almost always a deployment problem — the app user needs to access a file owned by root, and the fix is always chown or chmod, never chmod 777."

**Common Follow-Up Questions:**
- What is SUID bit? → Execute with owner's permissions (e.g., /usr/bin/passwd runs as root regardless of who calls it)
- What is `umask`? → Default permissions subtracted from new file/directory creation (022 = new files get 644)
- What is ACL? → Access Control List — more granular than standard rwx, set with setfacl

---

## SECTION 12: PACKER QUESTIONS

---

### Q146. What is Packer?

**Simple Interview Answer:**
Packer is an open-source tool by HashiCorp that automates the creation of machine images (AMIs, VMware templates, Docker images) from a single configuration file. Instead of manually configuring a server and making a snapshot, Packer launches a base image, runs provisioners (shell scripts, Ansible, etc.) to configure it, and creates a standardized "golden image" that can be used for consistent deployments.

**Real-Time Example:**
```hcl
# packer.pkr.hcl
source "amazon-ebs" "ubuntu" {
  ami_name      = "payment-service-base-${timestamp()}"
  instance_type = "t3.medium"
  region        = "us-east-1"
  source_ami_filter {
    filters = { name = "ubuntu/images/hvm-ssd/ubuntu-*-22.04-amd64-server-*" }
    owners  = ["099720109477"]  # Canonical
    most_recent = true
  }
  ssh_username = "ubuntu"
}

build {
  sources = ["source.amazon-ebs.ubuntu"]
  provisioner "shell" {
    script = "scripts/install-agents.sh"  # install monitoring, security agents
  }
  provisioner "shell" {
    inline = [
      "sudo apt-get update",
      "sudo apt-get install -y amazon-cloudwatch-agent awscli"
    ]
  }
}
```

**Key Points to Remember:**
- Packer = automated image builder, not infrastructure manager (that is Terraform)
- Golden image = pre-baked AMI with OS + agents + hardening
- Reduces startup time (agents pre-installed vs installed at boot)
- Consistent, repeatable builds — same config = same image
- Multi-builder: create images for AWS, Azure, VMware from one config
- Provisioners: shell, Ansible, Chef, Puppet

**Best Interview Line:**
"Packer turns server configuration from a manual art form into a repeatable engineering process — every AMI is built from the same code, tested, and ready to use, with no configuration drift possible."

**Common Follow-Up Questions:**
- What is a provisioner in Packer? → Step that installs software and configures the image (shell, Ansible, etc.)
- What is a post-processor? → Step after image creation: compress, upload to registry, tag
- How is Packer different from Docker? → Packer creates VM images (AMIs); Docker creates container images

---

### Q147. Why do we use golden images?

**Simple Interview Answer:**
A golden image is a pre-configured, standardized machine image (AMI) that includes the OS, security patches, monitoring agents, compliance configurations, and common tools — all pre-baked and tested. New instances launch from this golden image, so they are ready in minutes with consistent, compliant configuration. This eliminates configuration drift and reduces attack surface.

**Real-Time Example:**
Without golden image: 
- Each EC2 instance starts from bare Ubuntu → user data script installs 20 packages → 5-10 minutes startup
- Different teams use different base AMIs → inconsistent configurations
- New CVE: patch each running instance manually

With golden image:
- Weekly Packer build: Ubuntu + patches + CloudWatch agent + SSM agent + CIS hardening
- All EC2/EKS nodes use this golden AMI → consistent from day 1
- New CVE: rebuild golden image (5 minutes) → roll out new AMI to auto scaling group → done

**Key Points to Remember:**
- Pre-baked: agents, patches, compliance settings already in the image
- Immutable infrastructure: don't patch running servers, replace them with new golden image
- Reduced attack surface: unnecessary packages removed, CIS benchmarks applied
- Faster scaling: no user data script downloads → instances ready faster
- Consistency: all instances identical → no "works on this instance" issues
- Audit: image build is code in Git → fully reproducible

**Best Interview Line:**
"Golden images embody the principle of immutable infrastructure — when you need to change something, you rebuild the image, not patch the running server, which eliminates configuration drift permanently."

**Common Follow-Up Questions:**
- What is immutable infrastructure? → Never modify running servers — build new AMI, deploy new instances, terminate old ones
- How often do you rebuild the golden image? → Weekly or on every CVE patch, plus on AMI expiry
- What is CIS hardening? → CIS Benchmarks: security configuration standards applied to OS

---

### Q148. How do you create AMI using Packer?

**Simple Interview Answer:**
1. Install Packer
2. Write a Packer template (`.pkr.hcl`)
3. Run `packer init`, `packer validate`, `packer build`
4. Packer launches a temporary EC2 instance, runs provisioners, creates AMI, terminates the instance

```bash
# Install Packer
wget https://releases.hashicorp.com/packer/1.10.0/packer_1.10.0_linux_amd64.zip
unzip packer_1.10.0_linux_amd64.zip && mv packer /usr/local/bin/

# Validate template
packer validate packer.pkr.hcl

# Build AMI
packer build packer.pkr.hcl

# With variables
packer build \
  -var "aws_region=us-east-1" \
  -var "version=1.2.3" \
  packer.pkr.hcl
```

**Real-Time Example:**
In CI/CD pipeline:
```yaml
# Weekly AMI build pipeline
build-ami:
  schedule: "0 0 * * 0"  # Every Sunday midnight
  steps:
    - packer init .
    - packer validate .
    - packer build -machine-readable . | tee build.log
    # Packer outputs: AMI ID
    - AMI_ID=$(grep 'artifact,0,id' build.log | awk -F: '{print $NF}')
    - echo "New AMI: ${AMI_ID}" >> $GITHUB_STEP_SUMMARY
    # Update Terraform with new AMI ID
    - sed -i "s/ami-[a-z0-9]*/$(echo ${AMI_ID})/" terraform/eks/variables.tf
    - git commit -am "Update to AMI ${AMI_ID}"
```

**Key Points to Remember:**
- Packer needs IAM: `ec2:RunInstances`, `ec2:CreateImage`, `ec2:Describe*`
- `packer validate`: catches syntax errors before building
- `packer build -debug`: interactive debugging of build process
- Tag the AMI: version, build date, git SHA → easier to track
- Test the AMI before using in production (launch a test instance)
- Encrypt AMI with KMS key for security

**Best Interview Line:**
"Building AMIs with Packer is like writing a Dockerfile for virtual machines — the build is reproducible, testable, and version-controlled, with no manual clicking in the console."

**Common Follow-Up Questions:**
- How do you share AMIs across AWS accounts? → Packer post-processor: `amazon-import` or AMI sharing in AWS Console
- How do you version AMIs? → Tag with timestamp + git SHA; use SSM Parameter Store to store latest AMI ID
- What is a Packer communicator? → How Packer connects to the temporary instance (SSH or WinRM)

---

### Q149. How is Packer different from Terraform?

**Simple Interview Answer:**
- **Packer:** Creates machine images (AMIs, container images). Input: configuration template. Output: immutable golden image. Used before infrastructure is created.
- **Terraform:** Provisions and manages infrastructure (creates EC2 instances using the AMI, creates VPCs, databases). Input: configuration files. Output: running infrastructure. Used to deploy and manage cloud resources.

They complement each other: Packer creates the AMI → Terraform uses the AMI to launch EC2 instances.

**Real-Time Example:**
```
Step 1: Packer builds AMI
  Input: Ubuntu 22.04 + Ansible scripts
  Output: ami-0abc12345 (golden image)

Step 2: Terraform uses the AMI
  resource "aws_launch_template" "worker" {
    image_id = "ami-0abc12345"  # Packer output
  }
  resource "aws_autoscaling_group" "workers" {
    launch_template { id = aws_launch_template.worker.id }
  }
  Output: Running EKS nodes with golden AMI
```

**Key Points to Remember:**
- Packer: build images (one-time per version); Terraform: manage infrastructure (ongoing)
- Packer creates artifacts; Terraform manages state of running resources
- Both use HCL (HashiCorp Configuration Language)
- Pipeline: Packer build (weekly/on change) → output AMI ID → Terraform consumes it
- Terraform cannot build AMIs; Packer cannot manage running infrastructure
- Together: full immutable infrastructure pipeline

**Best Interview Line:**
"Packer and Terraform have a natural handoff — Packer bakes the golden image, and Terraform uses that image to provision the actual infrastructure. Together they make the entire stack immutable and reproducible."

**Common Follow-Up Questions:**
- Can Terraform trigger a Packer build? → Not directly, but CI/CD pipeline can chain them
- What if AMI doesn't exist yet when Terraform runs? → Pipeline must ensure Packer runs first
- What is a data source for AMI in Terraform? → `data "aws_ami" "latest"` to look up latest AMI by tag/name pattern

---

### Q150. Where will you use Packer in DevOps pipeline?

**Simple Interview Answer:**
Packer fits in the infrastructure provisioning layer of the pipeline:
1. **Weekly/scheduled:** Rebuild golden AMI with latest OS patches, security updates, and compliance settings
2. **On AMI dependency change:** When a new agent version, security hardening script, or base OS is updated
3. **Pre-Terraform:** AMI must exist before Terraform uses it for launch templates

The output AMI ID feeds into Terraform, which uses it for EKS node groups, EC2 auto scaling groups, and launch templates.

**Real-Time Example:**
```
DevOps Pipeline:
Week 1:
  Sunday midnight → Packer build triggered by CI
  → Downloads latest Ubuntu 22.04
  → Installs: CloudWatch agent, SSM agent, Datadog agent
  → Applies CIS hardening scripts
  → Creates AMI: ami-prod-2024-01-14
  → Stores AMI ID in SSM Parameter: /ami/eks/latest

  Monday: Terraform picks up new AMI ID
  → terraform plan shows: update EKS node group AMI
  → Engineer reviews → approves
  → EKS node groups roll over to new AMI (blue-green node rotation)
  → Old nodes drained and terminated
```

**Key Points to Remember:**
- Packer in CI: treat AMI builds as code — version, test, promote
- SSM Parameter Store: store latest AMI ID → Terraform reads from it
- Test AMI: launch a test instance from the AMI before promoting to production
- Chain: Packer → AMI test → Terraform plan → Terraform apply → Node rotation
- Frequency: weekly patches + on-demand for CVEs
- AMI retention: keep last 3 versions for rollback capability

**Best Interview Line:**
"Packer belongs at the foundation of the pipeline — it creates the trusted, compliant base that every other piece of infrastructure is built on, making security and consistency automatic."

**Common Follow-Up Questions:**
- How do you store Packer-built AMI IDs for Terraform? → AWS SSM Parameter Store or DynamoDB
- How do you roll out new AMI to running EKS nodes? → Update launch template + node group → rolling node replacement
- What is a Packer build server? → CI runner with AWS credentials to run Packer builds

---
