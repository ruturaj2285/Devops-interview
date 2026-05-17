# DevOps Interview Answers — Part 4
## Sections 13–15 + JD-Based Unique Questions + Scenario Questions

---

## SECTION 13: SCENARIO-BASED QUESTIONS

---

### Q151. A pod is running but service is not accessible. How will you troubleshoot?

**Simple Interview Answer:**
Follow this systematic approach:
1. Verify pod is actually Running and Ready: `kubectl get pods -n namespace`
2. Check pod labels match service selector: `kubectl describe service service-name`
3. Verify service has endpoints: `kubectl get endpoints service-name`
4. Test connectivity directly to pod IP: `kubectl exec -it test-pod -- curl http://pod-ip:port`
5. Check Ingress/ALB configuration
6. Check NetworkPolicy blocking traffic

**Real-Time Example:**
```bash
# Step 1: Pod status
kubectl get pods -n prod -l app=payment
# NAME                READY  STATUS   RESTARTS
# payment-xxx         1/1    Running  0  ← pod is running

# Step 2: Check service
kubectl describe svc payment-service -n prod
# Selector: app=payment-api  ← WRONG! pod label is app=payment

# Root cause: service selector mismatch
# Pod label: app=payment
# Service selector: app=payment-api → no match → no endpoints

# Step 3: Verify (no endpoints)
kubectl get endpoints payment-service -n prod
# NAME              ENDPOINTS
# payment-service   <none>     ← confirms selector mismatch

# Fix: update service selector to app=payment
kubectl patch svc payment-service -n prod -p '{"spec":{"selector":{"app":"payment"}}}'

# Verify fix
kubectl get endpoints payment-service -n prod
# payment-service   10.0.2.15:8080   ← now has endpoints
```

**Key Points to Remember:**
- `kubectl get endpoints` is the fastest way to verify service → pod binding
- No endpoints = selector mismatch or pods not Ready
- Pod Ready ≠ pod receives traffic. Readiness probe must pass too
- NetworkPolicy may block traffic even with correct selector
- Check ALB target group health if Ingress is involved
- kube-proxy must be running for ClusterIP services to work

**Best Interview Line:**
"A running pod with no service endpoints is the most common Kubernetes connectivity issue — the selector labels in the Service must exactly match the pod labels, and one typo breaks the whole connection."

**Common Follow-Up Questions:**
- What if endpoints exist but service is still unreachable? → Check NetworkPolicy, check kube-proxy, check pod readiness probe
- How do you test pod-to-pod connectivity? → `kubectl exec -it pod-a -- curl http://pod-b-ip:port`
- How do you check service DNS? → `kubectl exec -it pod -- nslookup payment-service.prod.svc.cluster.local`

---

### Q152. Deployment failed after a new release. What steps will you take?

**Simple Interview Answer:**
1. **Immediate:** Assess impact — how many users affected? Is it critical?
2. **Check deployment status:** `kubectl rollout status deployment/service`
3. **Check pod events:** `kubectl describe pod <failing-pod>`
4. **Check logs:** `kubectl logs <pod> --previous`
5. **Decide: Rollback or Fix Forward?** Critical service → rollback immediately. Minor issue → fix forward.
6. **Rollback:** `helm rollback service 0` or `kubectl rollout undo deployment/service`
7. **Communicate:** Notify team via Slack about rollback
8. **Post-incident:** Root cause analysis, add test to prevent recurrence

**Real-Time Example:**
```bash
# New release deployed → error rate spikes in Grafana

# 1. Check deployment
kubectl rollout status deployment/payment -n prod
# Waiting for deployment: 2 of 3 new replicas updated...
# error: deployment "payment" exceeded progress deadline

# 2. Check pod state
kubectl get pods -n prod | grep payment
# payment-v2-xxx   0/1  CrashLoopBackOff  3

# 3. Get logs
kubectl logs payment-v2-xxx --previous -n prod
# Error: Required environment variable DB_URL not set

# 4. Decision: rollback immediately (payment service = critical)
helm rollback payment -n prod
# Rolling back to revision 5...

# 5. Verify recovery
kubectl rollout status deployment/payment -n prod
# successfully rolled out

# 6. Fix the issue: add missing DB_URL to values.prod.yaml
# 7. Re-deploy with fix
```

**Key Points to Remember:**
- Rollback first, investigate second for critical services
- Document: what failed, what was the rollback, what will be fixed
- `--atomic` in Helm: prevents needing manual rollback
- Readiness probes must be properly configured to catch startup failures
- Test in staging first — most deployment failures are caught there
- Add post-deploy smoke test to pipeline to catch issues automatically

**Best Interview Line:**
"When a deployment fails, my priority order is: contain the blast radius, restore service, communicate status, then investigate — never spend 30 minutes debugging while production is down."

**Common Follow-Up Questions:**
- How long before you decide to rollback? → If error rate > threshold for > 5 minutes, rollback
- How do you prevent deployment failures? → Staging tests, `--atomic`, readiness probes, smoke tests
- What is canary deployment advantage here? → Only 5% of traffic would have been affected before catching it

---

### Q153. ALB is giving 502 error. How will you debug?

**Simple Interview Answer:**
502 = ALB received invalid response from target. Steps:
1. Check ALB target group — are targets healthy? Unhealthy targets = 502
2. Check target group health check path and port
3. Check pod/instance logs for application errors
4. Check security groups — is ALB SG allowed to reach targets on health check port?
5. Check if application is actually listening on the expected port
6. Check ALB access logs in S3 for `error_reason` field

**Real-Time Example:**
```bash
# 1. Check ALB target group in AWS Console OR:
aws elbv2 describe-target-health \
  --target-group-arn arn:aws:elasticloadbalancing:... \
  --query 'TargetHealthDescriptions[*].{Target:Target.Id,Health:TargetHealth.State,Reason:TargetHealth.Reason}'

# Result:
# [{"Target":"10.0.2.15","Health":"unhealthy","Reason":"Target.FailedHealthChecks"}]

# 2. Why is health check failing?
kubectl exec -it payment-pod -- curl http://localhost:8080/health
# 404 Not Found ← health check path wrong!

# ALB target group health check: GET /health
# App serves health check at: /api/health
# Fix: update ALB target group health check path OR update app

# 3. After fix: targets become healthy → 502 resolves
```

**Key Points to Remember:**
- 502 = bad response from target (500, timeout, connection refused)
- 504 = timeout (no response) — different from 502
- ALB access logs: `error_reason` field shows why each 502 occurred
- Most common causes: unhealthy targets, wrong port, wrong health check path, SG blocking
- After code deploy: health check endpoint changes can cause 502 spike
- Target deregistration delay: ALB waits N seconds before removing unhealthy target

**Best Interview Line:**
"When I see 502 from ALB, I go straight to the target group health status — if targets are unhealthy, the fix is there; if targets are healthy, I look at application logs for what error it is returning."

**Common Follow-Up Questions:**
- What is ALB access log format? → CSV log showing client IP, request, status code, backend IP, processing time, error_reason
- What is ALB connection draining? → ALB completes in-flight requests before removing deregistered target
- Can ALB return 502 without target group? → Yes, if target group is empty (no registered targets)

---

### Q154. Kubernetes node is not ready. What will you check?

**Simple Interview Answer:**
1. `kubectl describe node <node-name>` — check Conditions section (MemoryPressure, DiskPressure, PIDPressure, NetworkUnavailable, Ready)
2. SSH to the node (if accessible) and check `systemctl status kubelet`
3. Check `journalctl -u kubelet -n 50` for kubelet errors
4. Check node resource utilization: CPU, memory, disk
5. Check if CNI (network plugin) is working
6. Check CloudWatch or node metrics in Grafana

**Real-Time Example:**
```bash
kubectl describe node ip-10-0-2-15
# Conditions:
# Type            Status  Reason              Message
# DiskPressure    True    KubeletHasDiskPressure   disk usage >85%  ← ISSUE!
# Ready           False   KubeletNotReady

# SSH to node
ssh ec2-user@10.0.2.15

# Check disk
df -h
# /dev/nvme0n1p1  100G  95G  5G  95%  /   ← almost full!

# Find culprit
du -sh /var/log/containers/* | sort -rh | head -5
# 12G  /var/log/containers/datadog-agent.log  ← logging out of control

# Fix: clear log, add log rotation
truncate -s 0 /var/log/containers/datadog-agent.log
echo "" > /etc/logrotate.d/containers  # add rotation

# Node recovers
kubectl get nodes
# ip-10-0-2-15   Ready  ...
```

**Key Points to Remember:**
- Node conditions: Ready, MemoryPressure, DiskPressure, PIDPressure, NetworkUnavailable
- Kubelet: must be running on node for node to be Ready
- Container runtime (containerd/docker): must be running
- CNI plugin: must be running for network connectivity
- `kubectl drain node`: safely evict pods before maintenance
- `kubectl cordon node`: prevent new pods from scheduling (but existing pods stay)

**Best Interview Line:**
"A NotReady node tells you the kubelet can't maintain the desired state — the reason is always in `kubectl describe node` conditions and the kubelet logs on the node itself."

**Common Follow-Up Questions:**
- What is the difference between cordon and drain? → Cordon: no new pods; Drain: evict existing pods + cordon
- How do you uncordon a node? → `kubectl uncordon node-name`
- What is a node taint? → Prevents pods from scheduling unless they have matching toleration

---

### Q155. Application is slow after deployment. How will you investigate?

**Simple Interview Answer:**
Approach: Compare before vs. after metrics. Was it always slow or only after this deployment?
1. Grafana: compare P99 latency before and after deployment time
2. Check if new code changes could cause slowness (new DB query, removed cache, added external call)
3. Check pod CPU/memory — are pods being throttled?
4. Check DB metrics — slower queries? More connections?
5. Check distributed traces — which service/component is slow?
6. Check for GC pressure (Java) or memory issues causing slowdowns

**Real-Time Example:**
Grafana deployment annotation at 14:00. P99 latency went from 80ms → 600ms exactly at 14:00.

```bash
# 1. What changed in this deployment? Check git diff
git diff v1.8..v1.9 -- src/payment/service.py

# Found: removed Redis cache for user balance lookup
# Before: cache hit → 2ms; After: DB query every time → 600ms

# 2. Verify with distributed tracing (Jaeger)
# Trace shows: payment flow → user-service DB query: 520ms (was 2ms before)

# 3. Immediate: add back cache (or quick rollback while fix is planned)
# 4. Proper fix: restore cache with proper TTL

# Result: latency back to 80ms after cache restored
```

**Key Points to Remember:**
- Deployment annotation in Grafana = instant correlation between deploy and metrics change
- Slow after deploy → almost always a code change caused it (not infra)
- CPU throttling: pod shows low CPU but is actually throttled → increase limits
- N+1 queries: new feature makes N DB calls instead of 1 (common cause)
- Memory pressure: JVM GC running too often → latency spikes
- A/B comparison: run both v1 and v2 in canary → compare metrics

**Best Interview Line:**
"Slowness after deployment means the code changed something about how resources are used — the Grafana deployment marker is my starting point, and distributed tracing usually shows me the exact bottleneck within minutes."

**Common Follow-Up Questions:**
- What if slowness appears gradually, not immediately after deploy? → Memory leak or connection pool exhaustion — look at trending metrics
- How do you compare metrics before/after deploy? → Grafana: set timerange before deploy, add annotation, compare panels
- What is a flamegraph? → Visual representation of where CPU time is spent in profiling — helps find hot code paths

---

### Q156. Terraform apply failed midway. What will you do?

**Simple Interview Answer:**
A failed mid-apply can leave infrastructure in a partial state. Steps:
1. Read the error message carefully — what resource failed and why?
2. Check AWS Console — which resources were created before failure?
3. Fix the underlying issue (IAM permission, resource limit, naming conflict)
4. If state is corrupted: `terraform refresh` to sync state with actual AWS
5. Re-run `terraform plan` → verify it shows only what needs to be done
6. Re-run `terraform apply` — Terraform is idempotent, will only create missing resources

**Real-Time Example:**
```bash
terraform apply
# ...
# aws_eks_node_group.workers: Creating...
# Error: Error creating EKS Node Group: InvalidParameterException:
# You don't have permission to create role "eks-node-group-role"

# Root cause: missing IAM permission in the Terraform runner role

# Fix:
# 1. Add iam:CreateRole permission to the runner IAM role
# 2. Check what was already created
terraform state list  # see what is in state
aws ec2 describe-security-groups --filters Name=tag:Name,Values="eks-*"

# 3. Re-run apply (idempotent - won't re-create existing resources)
terraform apply
# Only creates the node group (previously created SG, VPC etc. are skipped)

# If state is truly corrupted:
terraform refresh  # sync state with reality
terraform plan     # check what needs to happen
```

**Key Points to Remember:**
- Terraform is idempotent: re-running apply is safe — won't duplicate existing resources
- `terraform refresh`: syncs state with actual cloud state (useful after partial apply)
- Mid-apply failure is not a disaster unless you ignore the error and run again blindly
- Check state file: `terraform state list` shows what Terraform thinks exists
- `terraform state rm resource`: remove a resource from state (without deleting it)
- `terraform import`: add a manually-created resource into state
- Always fix root cause before re-applying

**Best Interview Line:**
"A failed Terraform apply is recoverable — Terraform's idempotent design means you fix the error and re-run; it picks up from where it can, not from scratch."

**Common Follow-Up Questions:**
- What if Terraform creates a duplicate resource on re-apply? → It won't — it checks state first; only creates what is missing
- What is `terraform taint`? → Marks resource for replacement on next apply (deprecated, use `terraform apply -replace`)
- How do you force-recreate a specific resource? → `terraform apply -replace="aws_instance.server"`

---

### Q157. ArgoCD shows OutOfSync. How will you fix it?

**Simple Interview Answer:**
OutOfSync means cluster state ≠ Git state. Approach:
1. Click the app in ArgoCD UI → see the diff (what is different)
2. Determine cause: manual kubectl change, failed sync, Git change not applied yet
3. If it should be synced: click Sync button (or `argocd app sync <name>`)
4. If cluster state is correct and Git is wrong: update Git to match
5. If manual change was intentional and permanent: update Git to reflect it

**Real-Time Example:**
```bash
# Check ArgoCD app status
argocd app get payment-service
# Health: Healthy
# Sync Status: OutOfSync
# Diff: deployment.spec.replicas: cluster=5, git=3

# Someone ran: kubectl scale deployment payment -n prod --replicas=5
# Git says: replicas: 3

# Decision: was this intentional?
# If NO (unauthorized change): sync to revert to 3 replicas
argocd app sync payment-service
# ArgoCD applies git state → replicas back to 3

# If YES (intentional scale-up during peak):
# Update values.prod.yaml: replicas: 5
# git commit and push
# ArgoCD detects git change → becomes Synced
```

**Key Points to Remember:**
- Diff shows exactly what is different: file, field, cluster value vs git value
- `argocd app diff payment-service`: CLI diff view
- Sync = apply git state to cluster
- If auto-sync + self-heal: OutOfSync auto-resolves within 3 minutes
- `argocd app set --sync-policy automated`: enable auto-sync
- OutOfSync with health=Degraded: urgent — application is unhealthy AND out of sync

**Best Interview Line:**
"ArgoCD OutOfSync is not always bad — it tells you something changed, and whether that change is desired or a violation determines the correct response: sync to revert, or update Git to accept."

**Common Follow-Up Questions:**
- What is the difference between OutOfSync and Degraded? → OutOfSync: git≠cluster; Degraded: application itself is unhealthy (pods failing)
- How do you prevent manual changes causing OutOfSync? → Enable self-heal: ArgoCD auto-reverts manual changes
- What is ArgoCD app of apps and does OutOfSync propagate? → Parent app OutOfSync if child apps are OutOfSync

---

### Q158. CI/CD pipeline is failing during Docker build. What will you check?

**Simple Interview Answer:**
1. Read the build error — what line in Dockerfile failed?
2. Check if base image is accessible (network issue, rate limiting)
3. Check if required files exist (COPY command for non-existent files)
4. Check if build arguments or environment variables are set
5. Check disk space on CI runner
6. Check package installation failure (network, version change, incompatible version)
7. Run locally: `docker build --no-cache .` to reproduce

**Real-Time Example:**
```
CI pipeline fails:
Step 5/12: RUN pip install -r requirements.txt
# ERROR: Could not find a version that satisfies the requirement flask==2.0.99 (not found)

Cause: requirements.txt has a specific version that was deleted from PyPI

Options:
1. Downgrade: flask==2.0.3 (latest available)
2. Remove version pin: flask (use latest)
3. Use a dependency lock file (better): requirements.txt with exact versions that exist

Other common causes to check:
- Network timeout: pip install times out → retry or use a mirror
- Base image change: FROM python:3.11 changed to a newer digest → incompatibility
- Rate limiting: Docker Hub pulls limited without auth → use ECR base images
- Disk full: CI runner has no disk space → `df -h` on runner
```

**Key Points to Remember:**
- `--no-cache` flag: forces fresh build, bypasses cached layers (isolates issue)
- `--progress=plain`: shows full build output (not condensed)
- Pin base image versions: `FROM python:3.11.8-slim` not `FROM python:3.11-slim` (tag can change)
- Use `--cache-from` ECR for faster builds + avoid Docker Hub rate limits
- Linting: `hadolint Dockerfile` catches common issues before build
- Test Dockerfile changes locally before pushing

**Best Interview Line:**
"Docker build failures are almost always deterministic — the same Dockerfile on the same machine produces the same error. Reproducing locally with `--no-cache` and `--progress=plain` gives full visibility into exactly what failed."

**Common Follow-Up Questions:**
- What is Docker Hub rate limiting? → Free anonymous pulls limited to 100/6h; logged-in: 200; paid: unlimited
- How do you use BuildKit cache? → `--cache-from` and `RUN --mount=type=cache`
- What is a multi-stage build failure? → Error in one stage doesn't fail others — fix that specific stage

---

### Q159. Production CPU suddenly increased. How will you respond?

**Simple Interview Answer:**
Response follows SRE incident process:
1. **Assess severity:** How much increase? Is it causing service degradation (errors, latency)?
2. **Identify affected pods:** `kubectl top pods -n prod | sort -k3 -rn`
3. **Correlate with events:** Any recent deployment? Traffic spike? Cron job?
4. **Mitigate:** If causing issues — scale out (HPA or manual), rollback if post-deploy
5. **Investigate root cause:** Check logs, traces, profiling
6. **Fix and verify:** Deploy fix, confirm CPU returns to baseline

**Real-Time Example:**
```
10:00 AM: Grafana alert: "Payment service CPU > 80% for 10 minutes"

1. kubectl top pods -n prod
   payment-service-xxx    1/1  Running  92%CPU

2. Check Grafana: CPU increase started exactly at 9:58 AM
   Check ArgoCD: deployment at 9:55 AM (new version)

3. Decision: correlates with deployment → likely code issue
   
4. Immediate mitigation: scale out while investigating
   kubectl scale deployment payment-service --replicas=5 -n prod
   CPU drops to 50% across 5 pods (more headroom)

5. Investigate: check logs for expensive operations
   kubectl logs payment-service-xxx -n prod | grep -i "slow\|timeout\|error"
   Found: "Full table scan on transactions table - 2.5 seconds"
   New feature added unindexed DB query

6. Fix: add DB index, deploy hotfix
   CPU returns to 15% baseline
```

**Key Points to Remember:**
- First: is service degraded? → mitigation before investigation
- Correlate time: deployment, traffic spike, or cron job timing?
- CPU high but no errors → processing more traffic (expected, maybe scale)
- CPU high + errors → code issue (runaway loop, expensive query)
- HPA should auto-scale if configured correctly
- Profile after stabilizing — `kubectl exec -it pod -- python -m cProfile` or async-profiler

**Best Interview Line:**
"Sudden CPU spikes in production get a two-phase response: first contain (scale out or rollback to stop user impact), then investigate (what changed, why is CPU high) — never do them in reverse order."

**Common Follow-Up Questions:**
- What if CPU is high but no recent deployment? → Traffic increase, cron job, or downstream service failure causing retries
- How do you profile a live production pod without restarting? → `kubectl exec -it pod -- py-spy top --pid 1` or Java: `kill -3 <pid>` for thread dump
- What is CPU throttling vs CPU maxed out? → Throttled: hitting limit, getting slowed down; Maxed: at 100% of limit

---

### Q160. Database connection issue from pods. How will you troubleshoot?

**Simple Interview Answer:**
1. Check pod logs for connection error message (timeout? refused? auth failed?)
2. Test connectivity from pod: `kubectl exec -it pod -- nc -zv db-host 5432`
3. Check DNS resolution: `kubectl exec -it pod -- nslookup db-host`
4. Check security groups: is EKS node SG in RDS SG's inbound rules?
5. Check if DB is running: RDS Console → status, CloudWatch metrics
6. Check DB credentials: is secret correct? Has it been rotated?

**Real-Time Example:**
```bash
# Pod logs show:
# ERROR: could not connect to server: Connection refused
# Is the server running on host "prod-db.xxx.rds.amazonaws.com" and accepting TCP/IP connections on port 5432?

# Step 1: DNS resolution OK?
kubectl exec -it payment-pod -n prod -- nslookup prod-db.xxx.rds.amazonaws.com
# → resolves to 10.0.3.15 ✓

# Step 2: TCP port reachable?
kubectl exec -it payment-pod -n prod -- nc -zv 10.0.3.15 5432
# nc: connect to 10.0.3.15 port 5432 (tcp) failed: Connection refused

# Step 3: Is RDS available?
aws rds describe-db-instances --db-instance-identifier prod-db
# DBInstanceStatus: available ✓

# Step 4: Check security groups
# RDS SG inbound rules → port 5432 from sg-eks-workers
# FOUND: EKS worker SG id is sg-new-workers but RDS allows sg-old-workers

# Fix: update RDS SG inbound rule to allow sg-new-workers on port 5432
# OR: add new SG to existing rule

# Test: nc -zv → success
# Pod connects to DB ✓
```

**Key Points to Remember:**
- Security group mismatch is the #1 cause of DB connection issues in AWS
- NACLs at subnet level can also block (check subnet NACL rules)
- DB connection pool exhaustion: app has too many connections → check `max_connections`
- Credential rotation: new secret in SM but pod still using old env var → restart pod
- Multi-AZ failover: DB endpoint changes on failover? Use cluster endpoint, not instance endpoint
- VPC DNS: must have `enableDnsSupport: true` for RDS DNS to work

**Best Interview Line:**
"Database connection issues in AWS follow a checklist: DNS, TCP port, security group, credentials, then DB health — working through them systematically finds the root cause in under 10 minutes."

**Common Follow-Up Questions:**
- What is connection pool exhaustion? → App opens more connections than DB allows → new requests fail to connect
- How do you handle RDS multi-AZ failover? → Use the RDS endpoint (DNS-based) not instance endpoint — DNS updates automatically
- What is PgBouncer/ProxySQL? → Connection poolers that sit between app and DB — reduce connection count

---

### Q161. Secrets are exposed in Git. What immediate actions will you take?

**Simple Interview Answer:**
This is a security incident — respond immediately:
1. **Rotate/revoke the secret NOW** — assume it is already compromised
2. **Remove from Git history** — `git filter-branch` or `git-filter-repo` to purge the commit
3. **Scan for other leaks** — run GitLeaks on full repo history
4. **Audit access logs** — CloudTrail for AWS keys: were they used after the commit timestamp?
5. **Notify:** security team, management if required by policy
6. **Root cause:** how did it happen? Add pre-commit hooks to prevent recurrence

**Real-Time Example:**
```bash
# 1. IMMEDIATELY rotate the secret
# AWS key exposed? → deactivate in IAM Console NOW
aws iam deactivate-access-key --access-key-id AKIAIOSFODNN7EXAMPLE

# 2. Check CloudTrail for any usage
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=AccessKeyId,AttributeValue=AKIAIOSFODNN7EXAMPLE \
  --start-time "2024-01-15T10:00:00Z"  # since the commit time

# 3. Remove from Git history (AFTER rotating — rotation is priority #1)
git filter-repo --path config.yaml --invert-paths  # remove file
# OR if just one line:
git filter-repo --replace-text expressions.txt  # replace secret value with REDACTED

# 4. Force push (required since history is rewritten)
git push --force --all

# 5. Add pre-commit hook to prevent future
pre-commit install
# .pre-commit-config.yaml:
# - repo: https://github.com/gitleaks/gitleaks
#   hooks:
#   - id: gitleaks
```

**Key Points to Remember:**
- Speed is critical: rotate FIRST, then clean Git history
- `git history` does not disappear: GitHub/GitLab caches may still have old commits — contact support
- Assume compromised: audit CloudTrail for any usage of exposed credentials
- Check all forks and clones: they may have the exposed commit cached
- Post-incident: mandatory pre-commit secret scanning for all developers
- Regulatory: in fintech, exposed credentials may require regulatory disclosure

**Best Interview Line:**
"When a secret is exposed in Git, the first 5 minutes are critical — rotate or revoke the credentials before doing anything else, because the exposure time is more dangerous than the cleanup time."

**Common Follow-Up Questions:**
- What is GitLeaks? → Tool that scans Git history for committed secrets using regex patterns
- Can you truly remove a secret from public GitHub? → Contact GitHub security team — cached commits may remain for hours
- What is `git filter-repo`? → Modern replacement for `git filter-branch` — faster and safer for removing sensitive data

---

### Q162. Prometheus is not scraping metrics. What will you check?

**Simple Interview Answer:**
1. Check Prometheus targets page: `http://prometheus:9090/targets` — is the target showing and in what state?
2. Verify ServiceMonitor exists and labels match Prometheus configuration
3. Check pod has the `/metrics` endpoint accessible on the correct port
4. Check if pod has the annotation `prometheus.io/scrape: "true"` if using annotation-based discovery
5. Check Prometheus logs for scrape errors
6. Verify RBAC: Prometheus service account has permission to discover endpoints

**Real-Time Example:**
```bash
# 1. Check Prometheus targets UI OR via API
curl http://prometheus:9090/api/v1/targets | jq '.data.activeTargets[] | select(.labels.job=="payment-service")'
# Result: empty → target not discovered

# 2. Check ServiceMonitor
kubectl get servicemonitor -n monitoring
# payment-service-monitor → exists

kubectl describe servicemonitor payment-service-monitor -n monitoring
# selector: matchLabels: app=payment

# 3. Check if service has matching label
kubectl get svc payment-service -n prod -o yaml | grep labels
# labels:
#   app: payment-svc  ← MISMATCH! ServiceMonitor looks for app=payment

# Fix: update service label to match ServiceMonitor selector
kubectl patch svc payment-service -n prod -p '{"metadata":{"labels":{"app":"payment"}}}'

# 4. Verify: target appears in Prometheus UI after 1 minute
```

**Key Points to Remember:**
- ServiceMonitor label selector must match service labels
- Prometheus Operator: matches ServiceMonitor to Prometheus via `serviceMonitorSelector`
- `prometheus.io/scrape: "true"` annotation: for basic annotation-based discovery
- Port name: ServiceMonitor must reference correct named port from service
- RBAC: Prometheus SA needs `get/list/watch` on services, endpoints, pods
- Firewall/NetworkPolicy: Prometheus must reach target on metrics port

**Best Interview Line:**
"Prometheus scraping issues are 90% a label mismatch — ServiceMonitor labels must match service labels, and the service's port name must match what ServiceMonitor targets."

**Common Follow-Up Questions:**
- What is a PodMonitor? → Like ServiceMonitor but targets pods directly instead of via service
- What is Prometheus Operator? → Kubernetes operator that manages Prometheus + Alertmanager with CRDs
- How do you scrape a service in a different namespace? → ServiceMonitor with `namespaceSelector` field

---

### Q163. One environment works, but production fails. How will you compare?

**Simple Interview Answer:**
Systematically compare every variable between environments:
1. **Config diff:** Compare values.prod.yaml with values.staging.yaml — any difference?
2. **Image/version:** Is the same image tag deployed? Is staging ahead of prod?
3. **Secrets/env vars:** Are all required secrets available in prod namespace?
4. **Resource limits:** Is prod under-resourced compared to staging?
5. **Network:** Does prod have stricter security groups, WAF rules, or network policies?
6. **Dependencies:** Is the prod database/service version different from staging?

**Real-Time Example:**
```bash
# 1. Compare deployment configurations
kubectl get deploy payment -n staging -o yaml > staging.yaml
kubectl get deploy payment -n prod -o yaml > prod.yaml
diff staging.yaml prod.yaml

# Found: staging has DB_POOL_SIZE=20, prod has DB_POOL_SIZE=5
# Prod getting connection timeouts under load because pool too small

# 2. Compare image tags
kubectl get deploy payment -n staging -o jsonpath='{.spec.template.spec.containers[0].image}'
# staging: payment:abc123
kubectl get deploy payment -n prod -o jsonpath='{.spec.template.spec.containers[0].image}'
# prod: payment:def456 ← different image!

# 3. Check resource limits
# staging: memory: 512Mi limit
# prod: memory: 128Mi ← too low → OOMKilled under load

# 4. Check missing secrets
kubectl get secret -n staging | grep payment
kubectl get secret -n staging | grep payment
# prod is missing: payment-redis-secret ← Redis integration not configured in prod
```

**Key Points to Remember:**
- Config drift between environments is the #1 cause of "works in staging, fails in prod"
- Use same Helm chart for all environments — only values files differ
- Production traffic volume: prod may hit code paths that staging never exercises
- Prod data differences: real data may expose bugs that test data misses
- Log level: prod may be INFO while staging was DEBUG — less visibility in prod
- Strictly test with production-like data in staging before promotion

**Best Interview Line:**
"'It works in staging' tells me the code is probably fine — it does not work in production tells me the configuration, data, or load is different, and comparing them systematically always finds the difference."

**Common Follow-Up Questions:**
- How do you prevent environment config drift? → GitOps with per-env values files, code review for all value changes
- What is a production replica environment? → Staging environment configured identically to production for accurate testing
- How do you test with production data in staging? → Anonymized/masked data copy, or synthetic data that mimics production patterns

---

### Q164. Kubernetes autoscaling is not working. What will you check?

**Simple Interview Answer:**
1. Check if metrics-server is running: `kubectl get pods -n kube-system | grep metrics-server`
2. Verify HPA has metrics: `kubectl describe hpa <name>` — shows current vs target metric
3. Check if deployment has requests set: HPA needs CPU requests to calculate utilization
4. Verify pods are not at maxReplicas already
5. Check if scale-down cooldown is preventing scaling
6. For Cluster Autoscaler: check CA logs for pending pods
7. For Karpenter: check NodeClaim and NodePool status

**Real-Time Example:**
```bash
# HPA not scaling pods despite high CPU

kubectl describe hpa payment-hpa -n prod
# Reference: Deployment/payment-service
# Metrics:  cpu resource utilization (percentage of request): <unknown>/70
# ↑ UNKNOWN means metrics-server not returning metrics

kubectl get pods -n kube-system | grep metrics-server
# metrics-server-xxx   0/1   CrashLoopBackOff

kubectl logs metrics-server-xxx -n kube-system
# Error: connection refused: dial tcp 10.0.2.5:10250 kubelet not accessible

# Root cause: metrics-server cannot reach kubelet on port 10250
# Fix: add flag --kubelet-insecure-tls to metrics-server deployment
# (or configure proper TLS for kubelet)

# Verify after fix:
kubectl top pods -n prod  # now shows metrics
kubectl describe hpa payment-hpa -n prod
# Metrics: cpu: 85%/70% → HPA adds pods
```

**Key Points to Remember:**
- HPA requires metrics-server (for CPU/memory) or custom metrics adapter (for custom metrics)
- `<unknown>` metric in HPA = metrics-server problem
- CPU requests MUST be set on pods for HPA CPU utilization to work
- Scale-down stabilization window: default 5 minutes (prevents rapid oscillation)
- Cluster Autoscaler: only scales if pods are Pending due to insufficient resources
- Karpenter: check `kubectl get nodeclaim` for provisioning status

**Best Interview Line:**
"Autoscaling not working almost always comes down to metrics availability — HPA can't scale what it can't measure, and that means metrics-server must be running and pods must have resource requests defined."

**Common Follow-Up Questions:**
- What is metrics-server? → Kubernetes component that provides CPU/memory usage metrics for HPA and kubectl top
- What is KEDA? → Kubernetes Event-Driven Autoscaler — scales based on external events (SQS depth, Kafka lag, etc.)
- What if HPA scales up but nodes don't have capacity? → Pods go Pending → Cluster Autoscaler/Karpenter provisions new nodes

---

### Q165. A fintech application requires zero downtime deployment. How will you design it?

**Simple Interview Answer:**
Zero downtime deployment for fintech requires: rolling deployment strategy, proper readiness probes, graceful shutdown, PodDisruptionBudget, database-compatible migrations, and session/connection management.

**Real-Time Example:**
```yaml
# 1. Deployment strategy: rolling with no unavailability
strategy:
  rollingUpdate:
    maxUnavailable: 0    # never remove pod until replacement is ready
    maxSurge: 1          # add one extra pod during update

# 2. Readiness probe: traffic only when fully ready
readinessProbe:
  httpGet: { path: /health, port: 8080 }
  initialDelaySeconds: 15  # wait for JVM warmup
  failureThreshold: 3

# 3. Graceful shutdown: finish in-flight transactions
lifecycle:
  preStop:
    exec:
      command: ["sleep", "15"]  # ALB draining time
terminationGracePeriodSeconds: 60  # max time to finish requests

# 4. PodDisruptionBudget: always keep 2 pods running
apiVersion: policy/v1
kind: PodDisruptionBudget
spec:
  minAvailable: 2
  selector: { matchLabels: { app: payment } }
```

Database: additive-only schema migrations (never break backward compatibility).
ALB: reduce connection draining delay to 30s for faster deploys, ensure long-running transactions complete.

**Key Points to Remember:**
- maxUnavailable: 0 is non-negotiable for payment/fintech
- Readiness probe prevents traffic to cold or unhealthy pods
- PDB protects against simultaneous pod disruptions (during node upgrades)
- Graceful shutdown: handle SIGTERM, drain connection pools, finish in-flight payments
- DB migrations: forward-only, additive only in same deploy as code
- Blue-green alternative: full environment switch for maximum safety

**Best Interview Line:**
"Zero downtime in fintech is not just about deployment strategy — it is about every component in the chain: ALB draining, pod readiness, graceful shutdown, and database compatibility all working together perfectly."

**Common Follow-Up Questions:**
- What is a PodDisruptionBudget? → Policy limiting how many pods can be simultaneously unavailable during voluntary disruptions (node drain, cluster upgrade)
- How do you handle long-running payment transactions during pod shutdown? → SIGTERM handler: stop accepting new requests, wait for in-flight to complete (up to terminationGracePeriodSeconds)
- What is connection draining? → ALB waits N seconds before removing deregistered target, allowing in-flight requests to complete

---

## SECTION 14: FINTECH-SPECIFIC QUESTIONS

---

### Q166. How do you design secure infrastructure for fintech applications?

**Simple Interview Answer:**
Fintech requires defense-in-depth at every layer. Key elements:
- **Network:** VPC with private subnets, WAF on public endpoints, VPC Flow Logs
- **Access:** Multi-account AWS strategy, IAM least privilege, MFA for console, no direct prod access
- **Data:** Encryption at rest (KMS) and in transit (TLS 1.2+), tokenization for PII/card data
- **Audit:** CloudTrail for all API calls, application audit logs for financial transactions
- **Compliance:** PCI-DSS controls, SOC 2 controls, immutable audit logs in S3 with Object Lock
- **Runtime:** GuardDuty, Falco, WAF, DDoS protection (Shield)

**Real-Time Example:**
Payment processing architecture:
```
Internet → CloudFront + WAF (OWASP rules, rate limiting)
         → ALB (private scheme for internal APIs)
         → EKS (private subnet, IRSA, PSA enforced)
         → RDS (private subnet, encrypted, Multi-AZ)
         → Secrets Manager (KMS encrypted)
All traffic: TLS 1.2+
All data at rest: KMS encrypted
All API calls: CloudTrail logged
All transactions: application audit log → S3 (Object Lock, immutable)
```

**Key Points to Remember:**
- PCI-DSS: never store CVV, card numbers in plaintext
- Data tokenization: replace sensitive data with non-sensitive token
- Immutable audit logs: S3 Object Lock (WORM) — cannot be modified or deleted
- Privileged access management: break-glass access with extra approval + full logging
- Pen testing: regular penetration testing + bug bounty program
- Third-party risk: assess security of all integrations (payment gateways, banks)

**Best Interview Line:**
"Fintech infrastructure security is not a feature — it is the foundation. Every architectural decision must consider regulatory compliance, data protection, and audit requirements from day one."

**Common Follow-Up Questions:**
- What is PCI-DSS? → Payment Card Industry Data Security Standard — mandatory for any system handling card payments
- What is data tokenization? → Replace sensitive data (card number) with a random token that has no exploitable value
- What is SOC 2? → Service Organization Control 2 — audit framework for security, availability, and confidentiality

---

### Q167. How do you handle audit logging?

**Simple Interview Answer:**
Audit logging records every security-relevant action for compliance and forensics. Layers:
1. **AWS API audit:** CloudTrail — every AWS API call (who, what, when, from where)
2. **K8s audit:** EKS audit logs — every kubectl command, API server request
3. **Application audit:** Every financial transaction, user action, data access logged with user ID, timestamp, action, before/after state
4. **Database audit:** RDS audit log — every query that touches sensitive data

All audit logs must be: immutable, tamper-proof, retained per compliance requirements.

**Real-Time Example:**
Fintech audit trail for a payment transaction:
```json
{
  "timestamp": "2024-01-15T10:32:15.123Z",
  "correlation_id": "pay-abc-123",
  "action": "payment.processed",
  "user_id": "user-456",
  "session_id": "sess-789",
  "source_ip": "203.0.113.10",
  "amount": 500.00,
  "currency": "INR",
  "merchant_id": "merch-001",
  "result": "success",
  "payment_method_token": "tok-xxx",  // never store real card
  "service": "payment-service",
  "pod": "payment-pod-abc"
}
```
Logs → S3 with Object Lock (WORM) → Athena for queries → Kibana for real-time monitoring.

**Key Points to Remember:**
- Immutability: audit logs must not be modifiable (S3 Object Lock, append-only streams)
- Retention: regulatory minimum (often 7 years for financial records)
- Completeness: every action that affects financial data must be logged
- Non-repudiation: user ID + timestamp + action — undeniable record
- CloudTrail: management events (AWS API) + data events (S3 object access)
- Alert: anomalous patterns in audit logs (bulk data export, off-hours access)

**Best Interview Line:**
"Audit logging in fintech is not about debugging — it is about legal accountability. Every transaction log must be immutable, complete, and retrievable within minutes for regulatory compliance."

**Common Follow-Up Questions:**
- What is S3 Object Lock? → Write-once, read-many (WORM) — files cannot be overwritten or deleted for specified retention period
- How long do you retain audit logs? → RBI/SEBI guidelines: 5-7 years; GDPR: as long as necessary
- How do you detect anomalies in audit logs? → GuardDuty, CloudWatch anomaly detection, or ML-based analysis

---

### Q168. How do you protect customer financial data?

**Simple Interview Answer:**
Financial data protection: encryption everywhere + access control + data minimization.
1. **At rest:** KMS encryption for RDS, S3, EBS, Secrets Manager
2. **In transit:** TLS 1.2+ enforced everywhere, no HTTP allowed
3. **Application level:** Tokenize PAN (card numbers), hash PINs, mask in logs
4. **Access control:** No direct DB access for developers; data access via APIs only with logging
5. **Data minimization:** Store only what is needed; purge per data retention policy
6. **DSAR compliance:** Ability to identify and delete a specific customer's data (GDPR)

**Real-Time Example:**
Card payment data handling:
```
Customer enters card → encrypted in browser (TLS)
        ↓
API Gateway → WAF (TLS only, no plaintext)
        ↓
Payment Service → sends to PCI-certified payment processor (tokenization)
        ↓ receives token back
DB stores: user_id, amount, merchant_id, payment_token (not card number)
Audit log: payment processed (user_id, token, amount) → S3 Object Lock

What is NEVER stored:
- Full card number (PAN)
- CVV/CVV2
- PIN
- Magnetic stripe data
```

**Key Points to Remember:**
- PCI-DSS: never store CVV after authorization
- Tokenization: store token, process payment via payment gateway
- Encryption at rest: every database, every S3 bucket with customer data
- Field-level encryption: encrypt specific columns in DB (card number, SSN, Aadhaar)
- Data masking in logs: `**** **** **** 4242` not full card number
- Zero-trust: even internal services cannot access data they do not need

**Best Interview Line:**
"The safest way to protect financial data is to not store it — tokenization means we never have the raw card number in our systems, so even a complete database breach reveals nothing exploitable."

**Common Follow-Up Questions:**
- What is field-level encryption? → Encrypting specific database columns so even DBAs cannot read them without the key
- What is data masking? → Replacing real data with realistic fake data for non-prod environments
- What is PCI-DSS scope reduction? → Architect systems so card data never touches your infrastructure (tokenization)

---

### Q169. How do you manage encryption at rest and in transit?

**Simple Interview Answer:**
**At rest:** Enable encryption on every data store: RDS (KMS), S3 (SSE-KMS), EBS (KMS), EFS (KMS), Secrets Manager (KMS), DynamoDB (KMS). Use customer-managed KMS keys (CMK) for full control and audit.

**In transit:** Enforce TLS 1.2+ everywhere. ALB: HTTPS listener only, redirect HTTP to HTTPS. ACM certificates for all public endpoints. Internal services: mTLS via service mesh (Istio) or minimum TLS.

**Real-Time Example:**
AWS fintech encryption setup:
```hcl
# Terraform: RDS encrypted
resource "aws_db_instance" "main" {
  storage_encrypted = true
  kms_key_id       = aws_kms_key.rds.arn
}

# S3 bucket: force SSE-KMS
resource "aws_s3_bucket_server_side_encryption_configuration" "audit" {
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm     = "aws:kms"
      kms_master_key_id = aws_kms_key.s3.arn
    }
    bucket_key_enabled = true  # reduces KMS API calls/cost
  }
}

# ALB: HTTPS only, TLS 1.2+ policy
resource "aws_lb_listener" "https" {
  port            = "443"
  protocol        = "HTTPS"
  ssl_policy      = "ELBSecurityPolicy-TLS13-1-2-2021-06"  # TLS 1.2+
  certificate_arn = aws_acm_certificate.main.arn
}
```

**Key Points to Remember:**
- Customer Managed Keys (CMK): annual rotation, granular key policies, full CloudTrail
- SSL policy on ALB: use latest TLS security policies (no TLS 1.0/1.1)
- Certificate management: ACM auto-renews certificates (no manual renewal)
- Internal communication: mTLS for service-to-service inside cluster
- Database: column-level encryption for extremely sensitive fields
- Key rotation: annual for KMS CMK; certificate rotation: ACM handles automatically

**Best Interview Line:**
"Encryption is not optional in fintech — it is the last line of defense when all other controls fail. Every bit of customer data at rest or in transit must be encrypted with auditable key management."

**Common Follow-Up Questions:**
- What is TLS termination? → Decrypting TLS at the ALB — traffic from ALB to pod can be HTTP (inside VPC) or HTTPS (end-to-end)
- What is mTLS? → Mutual TLS — both client and server present certificates, verifying each other's identity
- What is bucket key in S3 SSE-KMS? → Reduces KMS API calls by caching a bucket-level key — cost optimization

---

### Q170. How do you ensure high availability for payment systems?

**Simple Interview Answer:**
Payment systems require 99.99%+ availability. Key designs:
1. **Multi-AZ deployment:** EKS nodes, RDS Multi-AZ, ElastiCache Multi-AZ
2. **No single point of failure:** ALB across all AZs, 3+ pod replicas, Multi-AZ DB
3. **Circuit breaker pattern:** Fail fast instead of hanging — prevents cascading failures
4. **Idempotency:** Payment operations idempotent — safe to retry without double-charging
5. **Queue-based decoupling:** SQS between services — payment can retry without losing requests
6. **Health checks and auto-recovery:** Pods restart on failure, nodes replaced by Cluster Autoscaler

**Real-Time Example:**
```
Payment Service HA Design:
- 3 EKS nodes across 3 AZs (us-east-1a, 1b, 1c)
- Payment service: 3 replicas (one per AZ)
- RDS: Multi-AZ (primary in 1a, standby in 1b)
- Redis: ElastiCache Multi-AZ (for idempotency keys)
- ALB: across all 3 AZs

Payment flow:
1. Client → ALB (routes to any healthy pod)
2. Payment pod → Redis (check idempotency key — prevent duplicate)
3. Payment pod → RDS (write transaction with ACID guarantees)
4. Payment pod → SQS (async notification to downstream)
5. SQS → Notification service (eventually consistent)

If AZ-1 goes down:
- ALB removes AZ-1 pods from routing automatically
- RDS fails over to standby in AZ-1b (~60 seconds)
- Redis fails over automatically
- Impact: ~60 second degradation, no data loss
```

**Key Points to Remember:**
- 99.99% = 52 minutes downtime per year; 99.999% = 5 minutes
- Database failover: ~60 seconds for Multi-AZ RDS — applications must handle reconnection
- Connection retry: application must retry DB connection on failover
- Idempotency keys: prevent double-charges on network retry
- Chaos engineering: regularly test HA by simulating AZ failure
- SQS DLQ: dead letter queue for failed payment events — no message loss

**Best Interview Line:**
"High availability for payment systems is about surviving failures gracefully — the architecture should be designed so that losing any single component is completely invisible to the customer."

**Common Follow-Up Questions:**
- What is idempotency in payments? → Same payment request processed multiple times = same result, no double-charge
- How long does RDS Multi-AZ failover take? → 60-120 seconds typically; connection must be retried by app
- What is circuit breaker pattern? → Temporarily stop calling a failing service to prevent cascading failures

---

### Q171. How do you manage disaster recovery?

**Simple Interview Answer:**
DR strategy depends on RTO (Recovery Time Objective) and RPO (Recovery Point Objective):
- **RTO:** Maximum acceptable downtime
- **RPO:** Maximum acceptable data loss

DR approaches:
1. **Backup and Restore (hours RTO):** Periodic snapshots, restore in another region
2. **Pilot Light (30 min RTO):** Minimal running infrastructure in DR region, scale up on disaster
3. **Warm Standby (15 min RTO):** Scaled-down copy running in DR region, scale up quickly
4. **Multi-Site/Active-Active (minutes RTO):** Full infrastructure in 2+ regions, traffic split

**Real-Time Example:**
Fintech warm standby DR:
```
Primary: us-east-1 (100% traffic)
DR: us-west-2 (warm standby, 20% capacity running)

RDS: cross-region read replica in us-west-2 (5-minute lag = RPO)
S3: cross-region replication (real-time)
ECR images: replicated to us-west-2
EKS: Terraform templates ready to apply in us-west-2

DR Test (quarterly):
1. Simulate primary region failure
2. Promote RDS read replica to primary in us-west-2
3. Scale up EKS node groups in us-west-2
4. Update Route53 to point to us-west-2
5. RTO: 15 minutes, RPO: 5 minutes
```

**Key Points to Remember:**
- Test DR regularly (quarterly at minimum) — untested DR is not DR
- RDS cross-region read replica: becomes primary during DR (promote via API)
- Route53 health checks + DNS failover: automatic traffic switch
- Document the DR runbook with exact steps and timings
- Backup validation: regularly restore from backup and verify data integrity
- Data replication lag = RPO — understand and accept it

**Best Interview Line:**
"DR is not a backup — it is a tested, documented, runnable process with defined RTO and RPO. If you haven't tested it quarterly, you don't know if it works when you actually need it."

**Common Follow-Up Questions:**
- What is the difference between RTO and RPO? → RTO: how long to recover; RPO: how much data can be lost
- What is active-active DR? → Both regions serve traffic simultaneously — instant failover, zero data loss
- How do you test DR without impacting production? → Run DR test in parallel environment, or use GameDay approach with staged failover

---

### Q172. What is RTO and RPO?

**Simple Interview Answer:**
- **RTO (Recovery Time Objective):** Maximum acceptable time for systems to be restored after a disaster. "We can tolerate 4 hours of downtime." Determines the recovery process speed.
- **RPO (Recovery Point Objective):** Maximum acceptable amount of data that can be lost. "We can tolerate losing 1 hour of data." Determines the backup/replication frequency.

**Real-Time Example:**
Payment system disaster:
- RTO = 1 hour: If systems are down, we must restore within 1 hour
- RPO = 5 minutes: We can lose at most 5 minutes of transaction data

This means:
- Backup/replication every 5 minutes (to meet 5-min RPO)
- DR process (restore + test + DNS cutover) must complete in 1 hour (to meet 1-hour RTO)
- Choose technology accordingly: RDS cross-region replica (seconds lag → better than 5-min RPO)

If business says "no data loss" → RPO = 0 → need synchronous replication (most expensive, highest complexity).

**Key Points to Remember:**
- Lower RTO + RPO = more expensive infrastructure (active-active)
- Higher RTO + RPO = cheaper (backup + restore)
- Business sets the requirements; tech designs to meet them
- Fintech often requires RTO < 4 hours, RPO < 15 minutes
- Always document and communicate RTO/RPO to stakeholders
- Regular DR tests verify you can actually meet stated RTO/RPO

**Best Interview Line:**
"RTO and RPO are not technical metrics — they are business decisions about acceptable risk. My job is to design infrastructure that meets the business's stated tolerance for downtime and data loss, not to invent my own."

**Common Follow-Up Questions:**
- What technology achieves RPO = 0? → Synchronous replication — every write confirmed in both regions before acknowledging
- What is the cost implication of lower RTO? → Active-active infrastructure doubles cost but achieves near-zero RTO
- How do you measure actual vs target RTO? → Time DR test from "failure declared" to "traffic restored" and compare to target

---

### Q173. How do you handle incident response?

**Simple Interview Answer:**
Incident response follows a structured process:
1. **Detection:** Monitoring alert fires or customer report
2. **Declaration:** Declare incident, assign severity (P1/P2/P3), open incident channel
3. **Communication:** Notify stakeholders — "We are investigating issue X, ETA: 30 min"
4. **Triage and Mitigation:** Identify root cause, apply immediate fix (rollback, scale out, failover)
5. **Resolution:** Service restored, communicate resolution
6. **Post-Incident Review (PIR):** Within 24-48 hours — blameless root cause analysis, action items

**Real-Time Example:**
P1 incident: Payment service down.
```
10:00 - Alert fires: payment_success_rate < 95%
10:01 - On-call acknowledges via PagerDuty
10:02 - Opens #incident-2024-01-15 Slack channel
10:03 - Status page updated: "Investigating payment processing issues"
10:05 - Root cause found: memory leak in v2.1 causing OOMKills
10:07 - Decision: rollback to v2.0
10:12 - Rollback complete, service recovering
10:15 - Payment success rate back to 99.9%
10:16 - Status page: "Issue resolved"
10:17 - All-clear to stakeholders

Next day: PIR document
- Root cause: memory leak introduced in v2.1 due to unbounded cache
- Impact: 15 minutes degraded, 0.5% transactions failed
- Fix: memory limit enforced + circuit breaker added
- Prevention: memory leak detection in staging load tests
```

**Key Points to Remember:**
- Severity levels: P1 (all users affected), P2 (many users), P3 (few users, workaround exists)
- Communicate early and often — radio silence during incidents makes things worse
- Separate incident bridge (Zoom/Google Meet) from investigation discussion
- Status page: external communication (PagerDuty StatusPage, Atlassian Statuspage)
- Blameless PIR: focus on process and system failure, not individual blame
- Action items must have owners and due dates

**Best Interview Line:**
"Incident response is a muscle — the team that handles incidents well has practiced the process, has clear runbooks, and treats every incident as a learning opportunity through blameless post-incident reviews."

**Common Follow-Up Questions:**
- What is a blameless post-mortem? → Analysis focused on systemic failures and process improvements, not individual blame
- What is a status page? → Public-facing page showing current system health and incident updates for customers
- What is MTTR? → Mean Time To Recover — average time from incident detection to resolution; key reliability metric

---

### Q174. How do you avoid direct production access?

**Simple Interview Answer:**
Direct production access creates risk: accidental changes, security breaches, compliance violations. Strategies:
1. **No SSH to prod nodes:** Use AWS Systems Manager Session Manager (audit trail, no open ports)
2. **No kubectl exec in prod:** kubectl access via RBAC — developers have read-only, only on-call gets exec access
3. **Break-glass access:** Emergency access with extra MFA + automatic logging + approval + auto-expiry
4. **All changes via code:** Infrastructure changes via Terraform (not console), app changes via CI/CD (not kubectl apply)
5. **Separate AWS accounts:** Dev/staging accounts ≠ production account. Developers only have production read access.

**Real-Time Example:**
Need to debug production issue without direct access:
```
1. Read pod logs: kubectl logs (read-only, allowed)
2. Check metrics: Grafana dashboard (read-only)
3. Search logs: Kibana (read-only)
4. Need to exec into pod? → Requires on-call role assumption + approval
   Log ticket: "Exec needed for pod X at time Y for reason Z"
   Approval: tech lead approves → temporary RBAC role granted
   All exec commands logged to CloudTrail + Kubernetes audit log
5. Fix? → Code change → PR → review → CI/CD deploys to prod
   Never: kubectl apply directly in prod
```

**Key Points to Remember:**
- AWS SSM Session Manager: SSH replacement with full session logging to S3/CloudWatch
- Just-in-time access: temporary elevated access with automatic expiry
- Pair debugging: never access prod alone — always with another engineer present
- Audit: every production access must be logged with reason
- Compliance: PCI-DSS requires dual control for prod changes
- Developer laptops: should not have direct prod kubeconfig — use RBAC with limited roles

**Best Interview Line:**
"The safest way to prevent prod incidents is to remove the ability to cause them accidentally — when all changes go through code review and CI/CD, there is no 'I accidentally deleted the database' scenario."

**Common Follow-Up Questions:**
- What is AWS Systems Manager Session Manager? → Browser-based shell access to EC2 instances without SSH or open inbound ports
- What is just-in-time (JIT) access? → Temporary elevated access granted for a specific purpose and automatically revoked
- What is the 4-eyes principle? → Critical actions require two people to authorize — prevents single point of human failure

---

## SECTION 15: HR / MANAGERIAL QUESTIONS

---

### Q175. Why do you want to join OrangeMantra?

**Simple Interview Answer:**
Based on what I have researched about OrangeMantra, you work on digital transformation and cloud-native projects for enterprise clients. This aligns with my expertise in building scalable, secure cloud infrastructure on AWS with Kubernetes, Terraform, and CI/CD automation. I am looking for a role where I can work on challenging projects, contribute to architecture decisions, and grow into a senior leadership role. The fintech and digital transformation focus is exactly the domain where I want to deepen my expertise.

**Key Points to Remember:**
- Research the company before the interview
- Connect your skills to their tech stack
- Show genuine interest, not just "good company, good salary"
- Mention specific things about the company (clients, products, technology)
- Express desire to contribute, not just receive

**Best Interview Line:**
"I want to join OrangeMantra because I want to do the kind of work you do — building production infrastructure that real businesses depend on, at scale, with the right engineering practices."

---

### Q176. Why are you looking for a change?

**Simple Interview Answer:**
I have had a great learning experience in my current role, but I am looking for the next step in my career — more ownership of architecture decisions, exposure to more complex cloud and Kubernetes challenges, and an opportunity to work in a team that values engineering excellence. I feel I have grown to my ceiling in my current organization and want to take on bigger challenges.

**Key Points to Remember:**
- Never speak negatively about current employer
- Frame it positively: growth, challenge, opportunity
- Be honest but diplomatic
- Connect your reasons to what the new company offers
- Show clarity about what you want next

**Best Interview Line:**
"I am not running away from anything — I am running toward a bigger challenge. I have built a strong foundation and I am ready to apply it at a larger scale."

---

### Q177. How do you handle pressure during production incidents?

**Simple Interview Answer:**
I stay calm and systematic. During a production incident, I focus on three things: contain the impact, communicate the status, and find the root cause — in that order. I do not panic because I trust the process we have built — runbooks, monitoring, rollback procedures. After the incident, I write a post-mortem to ensure we learn and improve, not to assign blame.

**Real-Time Example:**
During a critical payment system outage, I took charge, opened the incident channel, coordinated with the database and application teams, updated the status page every 10 minutes, and led the resolution within 20 minutes. After resolving it, I had a 5-minute cool-down before starting the root cause analysis — never rush the investigation when you are still stressed.

**Best Interview Line:**
"Pressure during incidents is just urgency — I handle it by following the process we built for exactly this situation, because panic is the enemy of systematic debugging."

---

### Q178. What is your strongest DevOps skill?

**Simple Interview Answer:**
My strongest skill is end-to-end production systems thinking — I can see how a code change flows from a developer's laptop through CI/CD, container build, deployment to Kubernetes, and how it affects monitoring and incident response. This systems-level view means I design solutions that work not just individually but together. Specifically, I am strongest in Kubernetes/EKS, Terraform IaC, and CI/CD automation — the trilogy that connects developers to production.

**Best Interview Line:**
"My strongest skill is not any single tool — it is the ability to connect all the pieces: infrastructure, deployment, security, and monitoring into a coherent system that works reliably under production pressure."

---

### Q179. What is your weakest area?

**Simple Interview Answer:**
I would say my weakest area is deep networking (BGP routing, advanced VPN configurations, on-premise data center networking). I am very strong with AWS networking (VPC, subnets, ALB, security groups), but deeper network engineering concepts are something I am actively improving. I have been learning more about this through AWS Advanced Networking and hands-on practice with on-premise connectivity scenarios.

**Key Points to Remember:**
- Acknowledge a real weakness, not a "fake weakness" (working too hard)
- Show you are aware and actively improving
- Choose a weakness that is not core to the job description
- Show growth mindset — learning, not stuck

**Best Interview Line:**
"I believe in honest self-assessment — my gap is deep on-premise networking, but I have a clear learning plan and every week I am more capable in that area than the week before."

---

### Q180. Are you comfortable working on multi-cloud?

**Simple Interview Answer:**
Yes. My primary expertise is AWS, where I have deep hands-on experience. I have also worked with GCP and Azure at a conceptual and operational level — the core concepts (compute, networking, IAM, storage) are similar, just with different service names and CLI syntax. I am also comfortable with multi-cloud tools like Terraform that abstract the differences. I am confident I can ramp up on Azure or GCP quickly given my strong cloud fundamentals.

**Best Interview Line:**
"Cloud fundamentals don't change between providers — IAM is IAM, VPC is VPC, Kubernetes is Kubernetes. Once you understand the concepts deeply on one cloud, learning another is a matter of weeks, not months."

---

## JD-BASED UNIQUE QUESTIONS (Not covered above)

---

### Q181. Difference between EKS, GKE, AKS, and self-managed Kubernetes.

**Simple Interview Answer:**
- **EKS (AWS):** Managed K8s control plane. Best AWS integration (IAM, ALB, ECR). Requires installing many add-ons (AWS LBC, CSI drivers). Node management via managed node groups or Karpenter.
- **GKE (GCP):** Most mature managed K8s. Autopilot mode: fully serverless nodes. Best out-of-box experience, fewer add-ons needed.
- **AKS (Azure):** Managed K8s on Azure. Good Azure AD integration. Cost: free control plane.
- **Self-managed:** You manage everything — control plane, worker nodes, etcd, upgrades, certificates. Most flexibility but highest operational burden. Use for on-prem or specific compliance requirements.

**Real-Time Example:**
- GKE Autopilot: Google manages nodes completely — you just deploy pods
- EKS: AWS manages control plane; you manage nodes (or use Fargate)
- AKS: Azure manages control plane; worker nodes charged separately
- Self-managed (kubeadm): on-prem bare metal or VMs where you own everything

**Key Points:**
- EKS control plane: $0.10/hour (~$72/month)
- GKE control plane: free (Autopilot mode)
- AKS control plane: free
- Self-managed: expensive in engineering time
- All provide the same Kubernetes API — workloads are portable

**Best Interview Line:**
"The choice between EKS, GKE, and AKS is usually determined by your existing cloud provider — if you are on AWS, EKS with Karpenter is the most cost-effective and integrated choice."

---

### Q182. How do you troubleshoot ImagePullBackOff?

**Simple Interview Answer:**
ImagePullBackOff means Kubernetes cannot pull the container image. Steps:
1. `kubectl describe pod <name>` — see exact error (wrong image name? auth issue? image doesn't exist?)
2. Check image name and tag: typo? Does the tag exist in ECR/registry?
3. Check imagePullSecret: is it configured for private registries?
4. In EKS: check node IAM role has ECR pull permissions
5. Check if ECR is in the same region as the EKS cluster
6. Test manually: `docker pull <image>` from a machine with the same credentials

**Real-Time Example:**
```bash
kubectl describe pod payment-xxx
# Events:
# Failed to pull image "123.dkr.ecr.us-east-2.amazonaws.com/payment:v1.0":
# no basic auth credentials

# Region mismatch! ECR is in us-east-1, but pull attempt from us-east-2
# Node in us-east-2 cannot pull from us-east-1 ECR without cross-region replication

# Fix: update image URL to correct region ECR
# OR: replicate ECR image to us-east-2
```

**Key Points:**
- Wrong image tag → image not found → ImagePullBackOff
- Private registry → imagePullSecret required (unless IRSA/node role covers ECR)
- ECR: node IAM role needs `ecr:GetAuthorizationToken` + `ecr:BatchGetImage`
- Rate limiting: Docker Hub → use ECR or authenticated pull
- `ErrImageNeverPull`: image pull policy is Never but image not on node

**Best Interview Line:**
"ImagePullBackOff tells me exactly three things to check: does the image exist, can the node authenticate to the registry, and is the image URL pointing to the right place?"

---

### Q183. What is the difference between ArgoCD and FluxCD?

**Simple Interview Answer:**
Both are GitOps CD tools for Kubernetes:
- **ArgoCD:** Rich UI, multi-cluster support, easy to adopt, App of Apps pattern, manual sync capability, broader community adoption. Easier for teams new to GitOps.
- **FluxCD:** More CLI-focused, GitOps toolkit (modular), tighter Git integration, good Helm controller, image update automation built-in. CNCF graduated project. Preferred by teams that want more automation.

**Real-Time Example:**
- ArgoCD: large team, multiple clusters, want UI visualization of all apps → ArgoCD's dashboard makes state visible to everyone
- FluxCD: small team, pure CLI workflow, want automated image tag updates and Git commits → FluxCD's image reflector controller automates this

Key difference: ArgoCD has a central server; FluxCD is distributed (runs controllers per cluster). For multi-cluster: ArgoCD has a hub-and-spoke model; FluxCD runs in each cluster independently.

**Best Interview Line:**
"ArgoCD and FluxCD both implement GitOps well — ArgoCD wins on UI and multi-cluster visibility; FluxCD wins on automation and tight Git integration. The choice depends on team workflow preference."

---

### Q184. What is the App of Apps pattern in ArgoCD?

**Simple Interview Answer:**
App of Apps is an ArgoCD pattern where a root "parent" Application manages multiple child Application resources in a Git repository. Instead of manually creating each ArgoCD Application in the UI, you define them in YAML in Git and the parent app syncs them all. This makes the entire ArgoCD setup reproducible and version-controlled.

**Real-Time Example:**
```yaml
# Root Application (parent - created manually once)
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata: { name: root-apps }
spec:
  source:
    repoURL: https://github.com/company/k8s-configs
    path: argocd/apps   # this folder contains child Application YAMLs
  destination:
    server: https://kubernetes.default.svc
    namespace: argocd

# argocd/apps/payment.yaml (child - managed by root app)
kind: Application
metadata: { name: payment-service }
spec:
  source:
    path: production/payment-service
    helm:
      valueFiles: [values.prod.yaml]
```
When you add a new service, add its Application YAML to `argocd/apps/` → root app syncs → new child app created automatically.

**Best Interview Line:**
"App of Apps turns ArgoCD itself into a GitOps-managed system — the entire cluster deployment topology is defined in Git, so rebuilding ArgoCD from scratch is just syncing one root app."

---

### Q185. What is Alertmanager?

**Simple Interview Answer:**
Alertmanager handles alerts sent by Prometheus. It receives alert notifications and performs: deduplication (combines identical alerts), grouping (bundles related alerts into one notification), routing (sends to right receiver based on labels), and silencing (mutes alerts during maintenance). It routes to Slack, PagerDuty, email, or any webhook.

**Real-Time Example:**
```yaml
# Alertmanager config.yaml
route:
  group_by: ['alertname', 'namespace']
  group_wait: 30s       # wait 30s before sending to group more alerts
  repeat_interval: 4h   # resend if still firing after 4h
  receiver: 'slack-warning'
  routes:
  - match: { severity: critical }
    receiver: 'pagerduty-oncall'  # P1 alerts go to PagerDuty
  - match: { severity: warning }
    receiver: 'slack-warning'    # warnings go to Slack

receivers:
- name: pagerduty-oncall
  pagerduty_configs:
    - service_key: ${PAGERDUTY_KEY}
- name: slack-warning
  slack_configs:
    - channel: '#alerts-warning'
      text: '{{ .CommonAnnotations.summary }}'
```

**Best Interview Line:**
"Alertmanager is the intelligent router between Prometheus and humans — it ensures the right person gets paged for critical issues, while less urgent alerts are batched to Slack without waking anyone up."

---

### Q186. Difference between shell script and Python script for DevOps.

**Simple Interview Answer:**
- **Shell script:** Best for: simple automation, file operations, pipeline glue code, system commands, quick one-liners. Already on every Unix system. No extra dependencies. Becomes hard to maintain for complex logic.
- **Python script:** Best for: complex logic, APIs, JSON/YAML parsing, error handling, reusable libraries. Better for: AWS SDK (boto3), Kubernetes SDK, HTTP requests. More readable, testable, and maintainable than complex bash.

**Real-Time Example:**
Use shell script:
```bash
#!/bin/bash
# Simple: restart a service if it's not running
if ! systemctl is-active --quiet nginx; then
    systemctl restart nginx
    echo "Restarted nginx at $(date)" >> /var/log/monitoring.log
fi
```

Use Python:
```python
# Complex: parse AWS Cost Explorer API, send Slack notification
import boto3, requests
ce = boto3.client('cost-explorer')
costs = ce.get_cost_and_usage(...)  # complex API call
# Parse JSON, calculate percentages, format message, send to Slack
```

**Key Points:**
- Shell: no extra dependencies, works everywhere, good for quick tasks
- Python: better for complex logic, better error handling, testable
- Rule of thumb: if it is more than 50 lines of shell, consider Python
- Ansible uses Python; Terraform CLI uses Go (but providers use Python/Go SDK)

**Best Interview Line:**
"I choose the right tool for the job — shell for system operations and glue code, Python for anything involving APIs, complex data parsing, or logic that I need to test and maintain long-term."

---

## JD-BASED SCENARIO QUESTIONS

---

### Q187. Ingress is created, but ALB is not created. What will you check?

**Simple Interview Answer:**
1. Check AWS Load Balancer Controller is running: `kubectl get pods -n kube-system | grep aws-load-balancer-controller`
2. Check Ingress annotations: `kubernetes.io/ingress.class: alb` is required
3. Check AWS LBC logs: `kubectl logs -n kube-system -l app.kubernetes.io/name=aws-load-balancer-controller`
4. Check IAM: LBC service account must have IRSA with ALB management permissions
5. Check subnet tags: `kubernetes.io/role/elb: 1` required on public subnets for internet-facing ALB

**Real-Time Example:**
```bash
kubectl logs -n kube-system aws-load-balancer-controller-xxx
# Error: InvalidSubnet: No subnets found. Tag kubernetes.io/role/elb=1 not found on any subnet

# Fix: tag the public subnets
aws ec2 create-tags --resources subnet-xxx \
  --tags Key=kubernetes.io/role/elb,Value=1

# Also verify IRSA
kubectl describe sa -n kube-system aws-load-balancer-controller
# Annotations: eks.amazonaws.com/role-arn: arn:aws:iam::...
# If missing: IRSA not configured → LBC has no permission to create ALB
```

**Best Interview Line:**
"When ALB is not created by AWS LBC, 90% of the time it is either missing subnet tags or missing IRSA permissions — the LBC logs tell you which one immediately."

---

### Q188. Pipeline deployed wrong image tag. How will you prevent this?

**Simple Interview Answer:**
Prevention: 1) Always use Git SHA as image tag (never latest). 2) Verify image exists in ECR before deploying. 3) Add image digest verification. 4) Use immutable tags in ECR (prevent overwriting). 5) Smoke test after deploy to verify correct version is running.

**Real-Time Example:**
```bash
# Prevention in CI/CD:
# 1. Set tag from Git SHA (not manual input, not latest)
IMAGE_TAG="${CI_COMMIT_SHA}"

# 2. Verify image exists before deploying
aws ecr describe-images \
  --repository-name payment-service \
  --image-ids imageTag=${IMAGE_TAG} || { echo "Image not found!"; exit 1; }

# 3. Deploy with exact tag
helm upgrade --install payment-service . --set image.tag=${IMAGE_TAG}

# 4. Verify deployed tag after deploy
DEPLOYED_TAG=$(kubectl get deployment payment-service -o jsonpath='{.spec.template.spec.containers[0].image}' | cut -d: -f2)
if [ "${DEPLOYED_TAG}" != "${IMAGE_TAG}" ]; then
  echo "ERROR: Wrong tag deployed!"
  exit 1
fi
```

**Best Interview Line:**
"Wrong image tag is always a process problem — using Git SHA as the immutable tag and verifying the deployed image matches the pipeline artifact makes it impossible to deploy the wrong version."

---

### Q189. Jenkins agent is not connecting. What will you check?

**Simple Interview Answer:**
1. Check agent process on agent machine: `ps aux | grep jenkins`
2. Check network: can agent reach Jenkins master on port 50000 (JNLP) or 22 (SSH)?
3. Check firewall: Jenkins master inbound port 50000 open?
4. Check secret token: agent config must match token shown on Jenkins master
5. Check Java version: Jenkins agent requires compatible Java
6. Check logs on agent: `cat /var/log/jenkins-agent.log`

**Real-Time Example:**
```bash
# On Jenkins agent machine:
# Check if agent is running
ps aux | grep jenkins
# Not running → start it

# Check connectivity to Jenkins master
nc -zv jenkins-master 50000
# Connection refused → firewall blocking port 50000

# Fix: open port 50000 in security group from agent IP to master
aws ec2 authorize-security-group-ingress \
  --group-id sg-jenkins-master \
  --protocol tcp --port 50000 \
  --cidr 10.0.2.0/24  # agent subnet
```

**Best Interview Line:**
"Jenkins agent connectivity issues are almost always network or authentication — port 50000 must be open from agent to master, and the secret token must match exactly."

---

### Q190. Deployment is successful but app is not working. What will you check?

**Simple Interview Answer:**
Deployment success ≠ app is correct. Check:
1. **Correct version deployed:** `kubectl get deployment -o jsonpath='{.spec.template.spec.containers[0].image}'`
2. **App logs after deploy:** `kubectl logs deployment/service --since=5m`
3. **Health endpoint:** `curl https://api.example.com/health`
4. **Smoke test:** test specific business functionality end-to-end
5. **Metrics:** Check Grafana — did error rate change after deployment?
6. **Config changes:** Did ConfigMap/Secret change? Pods may need restart

**Real-Time Example:**
Deploy succeeded, but payments are failing silently.
```bash
# New version deployed successfully (pods running)
# But Grafana shows payment_success_rate = 0

kubectl logs payment-service --since=5m | grep ERROR
# ERROR: Failed to connect to fraud-check service: timeout

# New code added a synchronous fraud check call
# Fraud check service was not upgraded → new API format mismatch

# Fix: deploy updated fraud-check service OR revert payment-service
# Lesson: integration tests in staging would have caught this
```

**Best Interview Line:**
"Deployment success means pods are running — application success means business metrics are healthy. Always verify both with smoke tests and monitoring after every deployment."

---

### Q191. Cloud cost suddenly increased. How will you investigate?

**Simple Interview Answer:**
1. **AWS Cost Explorer:** Check cost breakdown by service, account, region for the period
2. **Cost anomaly detection:** AWS Cost Anomaly Detection alerts for unusual spending
3. **Compare:** This month vs last month by service
4. **Common culprits:** New NAT Gateway transfers, EC2 instances not auto-terminated, RDS snapshots accumulated, ElasticSearch cluster left running, S3 data transfer increase, ALB requests spike

**Real-Time Example:**
```
Cost Explorer shows: $8,000 this week vs $2,000 last week.
Drill down by service:
- EC2: same as usual
- Data Transfer: $5,500 (was $200!) ← spike here

Drill down by type:
- NAT Gateway: $5,300 in data transfer charges

Investigation: new microservice was logging at DEBUG level to CloudWatch
→ 10GB logs per hour × 30 pods × $0.09/GB = $648/hour → $5,400/week

Fix:
1. Change log level from DEBUG to INFO immediately
2. Add CloudWatch log retention (delete after 7 days)
3. Set up Cost Anomaly Detection alert for > $500/day increase
```

**Best Interview Line:**
"When cloud cost spikes, I go to Cost Explorer and drill down by service then by resource type — the specific culprit is almost always visible within 5 minutes, and 80% of cost spikes are someone leaving something running or logging too much."

---

### Q192. IAM permission denied error comes in pipeline. How will you fix it?

**Simple Interview Answer:**
1. Read the exact error: `AccessDenied: User arn:aws:iam::123:role/ci-role is not authorized to perform: s3:PutObject on resource: arn:aws:s3:::my-bucket`
2. Identify: which action is denied, on which resource, for which IAM entity
3. Fix: add the missing permission to the IAM role policy
4. Verify: test the action with `aws iam simulate-principal-policy`

**Real-Time Example:**
```bash
# Error: AccessDenied - ecr:BatchGetImage
# Pipeline role: arn:aws:iam::123:role/github-actions-deploy

# Add missing permission to role policy
aws iam put-role-policy \
  --role-name github-actions-deploy \
  --policy-name ecr-pull-policy \
  --policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Action": ["ecr:GetAuthorizationToken","ecr:BatchGetImage","ecr:GetDownloadUrlForLayer"],
      "Resource": "*"
    }]
  }'

# Test the policy before trusting it
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::123:role/github-actions-deploy \
  --action-names ecr:BatchGetImage \
  --resource-arns "arn:aws:ecr:us-east-1:123:repository/payment-service"
```

**Best Interview Line:**
"IAM permission denied errors are self-describing — they tell you exactly what action was denied on what resource for what role. Reading the error carefully is 80% of the solution."

---

### Q193. S3 access denied error is coming. How will you debug?

**Simple Interview Answer:**
S3 access is controlled by three things: IAM policy (identity), S3 bucket policy (resource), and S3 Block Public Access settings. Debug: check all three.
1. Check IAM policy on the requester: does it have the required action on the bucket ARN?
2. Check S3 bucket policy: does it deny or not allow the requester?
3. Check Block Public Access settings: if trying to make something public, is Block Public Access blocking it?
4. Check KMS key policy if bucket is KMS-encrypted

**Real-Time Example:**
```bash
# Error: AccessDenied when payment-service pod tries to s3:GetObject

# 1. Check pod's IRSA role
ROLE_ARN=$(kubectl get pod payment-xxx -o jsonpath='{.metadata.annotations.eks\.amazonaws\.com/role-arn}')

# 2. Check if role has S3 permission
aws iam get-role-policy --role-name payment-role --policy-name s3-access
# Not found → missing policy

# 3. Check bucket policy
aws s3api get-bucket-policy --bucket payment-receipts
# Explicit Deny for all except specific role → our role not in allow list

# Fix: add payment-role to bucket policy OR add S3 inline policy to role
# Both work; bucket policy is more centralized for audit
```

**Best Interview Line:**
"S3 access denied is like a three-lock door — IAM, bucket policy, and Block Public Access all must allow the request, and any one of them can deny it. Methodically check each one."

---

### Q194. NAT Gateway cost is high. How will you reduce it?

**Simple Interview Answer:**
NAT Gateway charges: $0.045/hour per NAT + $0.045/GB data processed. High cost means either many NAT Gateways or high data transfer.
1. **Reduce NAT Gateways:** Share one NAT Gateway across multiple subnets (if HA not critical in all AZs)
2. **Use VPC Endpoints:** S3 and DynamoDB VPC endpoints are free — traffic doesn't go through NAT
3. **Use ECR VPC Interface Endpoint:** Docker image pulls through NAT are expensive; ECR endpoint eliminates this cost
4. **ECR image caching:** Pull image once to ECR, all pods pull from ECR endpoint (no internet)
5. **Reduce unnecessary internet traffic:** Fix logging misconfiguration, remove external API calls that can be internal

**Real-Time Example:**
```
Monthly NAT cost: $3,200 (was $400 last month)

Investigation: New service added → pulling from external package registry every pod startup
→ 50 pods × 500MB image = 25GB per deploy × 10 deploys/day = 7.5TB/month
→ $337 per month just for one service's image pulls

Fix:
1. Mirror all images to ECR (no external pulls)
2. Add ECR VPC Interface Endpoint → no NAT for ECR traffic
3. Add S3 VPC Gateway Endpoint → no NAT for S3 traffic
Result: NAT cost back to $400/month
```

**Best Interview Line:**
"The fastest way to reduce NAT Gateway cost is to use VPC endpoints — S3 and ECR VPC endpoints are free and eliminate the most common high-volume traffic through NAT."

---

### Q195. Public API is getting attacked. How will you protect it?

**Simple Interview Answer:**
1. **WAF:** Block SQL injection, XSS, known bad inputs (AWS Managed Rules)
2. **Rate limiting:** WAF rate-based rules — block IP if > N requests/5 min
3. **IP-based blocking:** WAF IP sets to block known bad IPs
4. **Shield Advanced:** DDoS protection for volumetric attacks
5. **Geo-blocking:** WAF geo match to allow only expected countries
6. **CloudFront:** Absorb DDoS at edge, reduce traffic to origin
7. **API Gateway throttling:** Request rate limiting at API level

**Real-Time Example:**
```
Attack pattern: credential stuffing on /auth/login endpoint
- 50,000 requests/minute from 200 different IPs
- Causing 504 timeouts for legitimate users

Immediate response:
1. WAF rate rule: block IP if > 20 requests/minute to /auth/login
2. Enable Shield Advanced for DDoS volumetric protection
3. CloudFront: enable enhanced DDoS mitigation
4. CAPTCHA: add WAF CAPTCHA challenge to /auth/login

Long-term:
5. Implement exponential backoff on failed logins
6. Add MFA requirement after N failed attempts
7. Bot detection: WAF Bot Control managed rule group
```

**Best Interview Line:**
"Responding to an API attack requires immediate mitigation (rate limiting, IP blocking) followed by proper hardening — the goal is to make attacking your API more expensive for the attacker than the value they would gain."

---

## KEY PREPARATION QUESTIONS (Most Important JD-Based)

---

### Q196. Explain your Kubernetes deployment flow.

**Answer:**
```
Developer pushes code to feature branch
    ↓
GitHub Actions / GitLab CI triggers:
  Stage 1: Lint + unit tests
  Stage 2: Docker build (multi-stage, BuildKit)
             DOCKER_BUILDKIT=1 docker build --cache-from ECR:latest .
  Stage 3: Trivy image scan (CRITICAL CVEs = fail build)
  Stage 4: Push to ECR: 123.dkr.ecr.us-east-1.amazonaws.com/payment:abc1234
    ↓
PR merged to main branch:
  ArgoCD Image Updater OR CI updates values.prod.yaml: image.tag: abc1234
  git commit + push to k8s-configs repo
    ↓
ArgoCD detects Git change (webhook or 3-minute poll):
  Renders Helm chart with new values
  Compares with cluster state → OutOfSync
  Syncs: kubectl apply (rolling update strategy)
    ↓
Kubernetes rolling update:
  maxUnavailable: 0, maxSurge: 1
  Creates 1 new pod (v2) → waits for readiness probe to pass
  Removes 1 old pod (v1) → repeats for each pod
    ↓
Post-deployment:
  Smoke test job: curl https://api.example.com/health → 200
  Grafana: error rate, P99 latency normal for 10 minutes
  ArgoCD: shows Synced + Healthy
  Slack: ✅ payment-service v2 deployed successfully
```

---

### Q197. Explain CI/CD pipeline from code commit to production deployment.

**Answer:**
(Full end-to-end description)

```
Code Commit (Developer):
  git push feature/payment-improvement
        ↓
CI Trigger (GitHub Actions):
  on: push to feature/* branches
        ↓
Stage 1 - Validate:
  - terraform fmt check
  - helm lint
  - Go/Python lint
  - Unit tests (pytest/go test)
  - SAST scan (Semgrep)
  - Secret detection (GitLeaks)
        ↓
Stage 2 - Build:
  - Docker multi-stage build
  - Tag: IMAGE_TAG=${CI_COMMIT_SHA}
  - Build cache from ECR (--cache-from)
        ↓
Stage 3 - Security Scan:
  - Trivy image scan → CRITICAL = fail
  - OWASP dependency check
  - Checkov for IaC (Terraform/Helm)
        ↓
Stage 4 - Publish:
  - docker push to ECR: payment-service:abc1234
        ↓
Stage 5 - Deploy Dev (auto):
  - helm upgrade --install payment-service -f values.dev.yaml
  - Wait for rollout: kubectl rollout status
  - Smoke test: curl /health → 200
        ↓
PR Review:
  - Code review + terraform plan review
  - Approval by 2 engineers
        ↓
Merge to main:
        ↓
Stage 6 - Deploy Staging (auto):
  - Same as dev but -f values.staging.yaml
  - Integration tests run
        ↓
Stage 7 - Production Approval:
  - GitHub Environment protection rule
  - Required reviewers: tech lead
  - Shows terraform plan + deployment diff for review
        ↓
Stage 8 - Deploy Production:
  - helm upgrade --install --atomic --timeout 5m
    -f values.prod.yaml --set image.tag=abc1234
  - Kubernetes rolling update (maxUnavailable: 0)
  - Smoke tests
  - Grafana health check
  - Slack notification: ✅ Deployed
```

---
