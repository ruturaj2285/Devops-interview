# DevOps / Cloud / AWS / Kubernetes Interview Answers
## Part 1: Self-Introduction + AWS + Kubernetes

---

## SECTION 1: SELF-INTRODUCTION / PROJECT QUESTIONS

---

### Q1. Tell me about yourself and your DevOps experience.

**Simple Interview Answer:**
I have X years of experience in DevOps and Cloud engineering. My core skills include AWS infrastructure design, Kubernetes, Terraform for IaC, CI/CD pipeline automation, Docker containerization, and production monitoring using Prometheus and Grafana. I have worked on building scalable, secure, and highly available cloud infrastructure for production environments. I have hands-on experience managing multi-environment setups — dev, staging, and production — and I focus on automation to reduce manual work and human errors.

**Real-Time Example:**
In my current project, I manage AWS infrastructure using Terraform, deploy applications on EKS using Helm charts, and run CI/CD pipelines using GitHub Actions or GitLab CI. I have set up Prometheus and Grafana for monitoring and integrated security scanning in the pipeline using tools like Trivy and Checkov.

**Key Points to Remember:**
- Mention years of experience and key tools clearly
- Always highlight production experience
- Mention cloud + containers + IaC + CI/CD + monitoring
- Tailor to AWS, Kubernetes, Terraform for this JD
- Keep it under 2 minutes

**Best Interview Line:**
"I don't just deploy code — I design and automate the entire lifecycle from infrastructure provisioning to production monitoring and incident response."

**Common Follow-Up Questions:**
- What was your most challenging project? → Explain a migration or incident you handled.
- What tools do you use daily? → Name your CI/CD, IaC, monitoring tools.
- What is your team size? → Give honest answer, mention collaboration.

---

### Q2. Explain one end-to-end cloud project you handled.

**Simple Interview Answer:**
I worked on a project where we migrated a monolithic application to a microservices architecture on AWS EKS. The infrastructure was provisioned using Terraform — VPC, subnets, EKS cluster, RDS, ALB, and IAM roles. Applications were containerized using Docker, Helm charts were created for each service, and deployments were managed through GitLab CI/CD with ArgoCD for GitOps. We set up Prometheus and Grafana for monitoring, and ELK stack for centralized logging.

**Real-Time Example:**
- Terraform created VPC with public and private subnets, NAT Gateway, EKS cluster
- Docker images were built in GitLab CI, pushed to ECR
- ArgoCD deployed Helm charts from Git to EKS
- ALB Ingress Controller exposed services externally
- CloudWatch + Prometheus monitored the cluster health
- Secrets were stored in AWS Secrets Manager and injected via External Secrets Operator

**Key Points to Remember:**
- Cover infrastructure, CI/CD, deployment, monitoring, and security
- Mention specific AWS services used
- Show ownership — "I designed", "I configured"
- Mention challenges you solved
- Keep the flow: infra → build → deploy → monitor

**Best Interview Line:**
"I built the entire stack from VPC to production deployment — infrastructure as code, containerized workloads, automated pipelines, and end-to-end observability."

**Common Follow-Up Questions:**
- How did you handle secrets? → AWS Secrets Manager + External Secrets Operator
- How did you handle rollback? → ArgoCD rollback or Helm rollback
- What was your team size? → Be honest, mention coordination with dev team

---

### Q3. What was your role in cloud architecture design?

**Simple Interview Answer:**
My role was to design the cloud architecture based on the application requirements. This included choosing the right AWS services, designing the VPC network topology, defining security boundaries using subnets and security groups, setting up IAM roles with least privilege, designing the Kubernetes cluster on EKS, and ensuring high availability by using multi-AZ deployments. I also reviewed architecture for cost optimization and compliance requirements.

**Real-Time Example:**
For a fintech project, I designed a 3-tier architecture:
- Web layer: ALB + WAF in public subnet
- App layer: EKS pods in private subnet
- Data layer: RDS in isolated subnet with no internet access
- Secrets managed via KMS and Secrets Manager
- CloudTrail enabled for audit logging

**Key Points to Remember:**
- Network design: VPC, subnets, routing
- Security design: IAM, security groups, WAF, KMS
- Availability: multi-AZ, auto scaling
- Cost: right-sizing, reserved instances, spot
- Compliance: CloudTrail, GuardDuty, Config

**Best Interview Line:**
"Good architecture is not just about making it work — it is about making it secure, cost-efficient, and resilient to failures from day one."

**Common Follow-Up Questions:**
- How do you handle DR? → Multi-region or backup + restore strategy
- How do you reduce cost? → Right-sizing, auto scaling, Savings Plans
- Did you use any architecture frameworks? → AWS Well-Architected Framework

---

### Q4. Have you worked on production systems? What issues did you solve?

**Simple Interview Answer:**
Yes, I have worked on production systems. Some common issues I have solved include pod CrashLoopBackOff due to misconfigured environment variables, ALB 502 errors caused by unhealthy backend pods, Terraform state lock issues, CI/CD pipeline failures due to Docker build errors, and memory leak issues in pods identified through Grafana dashboards.

**Real-Time Example:**
Once, our payment service pods were restarting repeatedly in production. I checked the pod logs using `kubectl logs` and found the app was failing to connect to the database because the Kubernetes secret had an expired password. I rotated the secret in AWS Secrets Manager, updated the External Secrets Operator sync, and the pods recovered without any manual restart.

**Key Points to Remember:**
- Always describe issue → investigation → root cause → fix
- Mention tools used during troubleshooting
- Show calm and systematic approach
- Mention monitoring that helped detect the issue
- Mention prevention steps taken after fix

**Best Interview Line:**
"In production, speed matters but accuracy matters more — I always follow a structured approach: observe, diagnose, fix, and document."

**Common Follow-Up Questions:**
- How did you prevent the same issue? → Alert, runbook, or config change
- What was the business impact? → Quantify if possible (downtime duration, users affected)
- Who was involved in the fix? → Team collaboration

---

### Q5. Explain a critical incident you handled.

**Simple Interview Answer:**
One critical incident I handled was when our EKS cluster's nodes became NotReady during peak traffic hours. I quickly cordoned the unhealthy nodes to prevent new pods from scheduling there, checked node logs and found a disk pressure issue. The root cause was container log files filling up the disk. I immediately cleaned old logs, added a log rotation policy, and added a disk space alert in Prometheus so it never happened again.

**Real-Time Example:**
- Alert fired: Node NotReady
- Checked: `kubectl describe node` → DiskPressure condition
- Found: /var/log/containers taking 95% disk
- Fixed: Deleted old logs, applied log rotation via DaemonSet
- Prevented: Added Prometheus alert for disk > 80%
- Total downtime: ~10 minutes

**Key Points to Remember:**
- Show calm under pressure
- Follow structured approach: detect → assess → mitigate → fix → prevent
- Mention tools used: kubectl, Grafana, CloudWatch
- Mention communication during incident
- Mention post-incident review

**Best Interview Line:**
"When a critical incident hits production, my first job is containment — stop the bleeding first, then find the root cause."

**Common Follow-Up Questions:**
- How did you communicate during the incident? → Slack, incident bridge call
- Did you write a post-mortem? → Yes, root cause + action items
- How long did it take to resolve? → Give approximate time

---

### Q6. How do you manage infrastructure for multiple environments?

**Simple Interview Answer:**
I use Terraform workspaces or separate state files per environment — dev, staging, prod. Each environment has its own VPC, EKS cluster, and RDS. I use a common Terraform module structure where the same modules are reused across environments, only variables change. For Kubernetes, I use separate namespaces or separate clusters per environment. Helm values files are maintained per environment.

**Real-Time Example:**
```
environments/
  dev/
    main.tf
    variables.tf
    terraform.tfvars
  staging/
    main.tf
    terraform.tfvars
  prod/
    main.tf
    terraform.tfvars
modules/
  vpc/
  eks/
  rds/
```
Each environment calls the same modules with different variable values. Prod has higher instance sizes, multi-AZ enabled, and stricter security groups.

**Key Points to Remember:**
- Reusable modules, different variable files per env
- Separate state files per environment
- Prod always has stricter security and higher availability
- Use naming conventions: `project-env-resource`
- Never apply to prod without testing in staging first

**Best Interview Line:**
"Infrastructure should be like a product — reusable modules, consistent structure, and environment-specific configuration through variables, not code changes."

**Common Follow-Up Questions:**
- Do you use Terraform workspaces? → Yes, but separate state files are safer for prod isolation
- How do you promote from staging to prod? → Same code, approved tfvars, manual approval gate
- How do you handle environment-specific secrets? → AWS Secrets Manager with env-prefixed paths

---

### Q7. How do you ensure deployment does not impact customers?

**Simple Interview Answer:**
I use rolling updates, blue-green deployments, or canary deployments to ensure zero downtime. In Kubernetes, rolling update strategy is the default — it replaces old pods gradually. For critical services, I use blue-green where the new version runs side by side, and traffic is switched only after health checks pass. I also use readiness probes so traffic only goes to pods that are fully ready.

**Real-Time Example:**
For a payment API deployment:
- Set `maxUnavailable: 0` and `maxSurge: 1` in deployment rolling update strategy
- Added readiness probe: HTTP GET /health — pod only gets traffic when it returns 200
- Deployed during low traffic window
- Monitored error rate in Grafana during rollout
- If error rate increased, triggered rollback immediately

**Key Points to Remember:**
- Rolling update: gradual pod replacement, zero downtime
- Blue-green: full new environment, instant switchover
- Canary: small % of traffic to new version first
- Readiness probes: prevent traffic to unhealthy pods
- Always monitor during deployment

**Best Interview Line:**
"Zero-downtime deployment is not a single feature — it is a combination of deployment strategy, health checks, traffic routing, and real-time monitoring working together."

**Common Follow-Up Questions:**
- How do you rollback if deployment fails? → `kubectl rollout undo` or Helm rollback
- How do you test in staging? → Same deployment process, same Helm chart
- What monitoring do you watch during deployment? → Error rate, latency, pod restarts

---

### Q8. What DevOps tools have you used in your current project?

**Simple Interview Answer:**
In my current project I use: AWS (EKS, ECR, S3, RDS, ALB, Secrets Manager, KMS, CloudWatch), Terraform for IaC, Docker for containerization, Helm for Kubernetes package management, GitLab CI or GitHub Actions for CI/CD, ArgoCD for GitOps, Prometheus and Grafana for monitoring, ELK stack for logging, and Trivy/Checkov for security scanning.

**Real-Time Example:**
- Code commit → GitLab CI triggers pipeline
- Pipeline: lint → test → Docker build → Trivy scan → push to ECR
- ArgoCD detects new image tag in Git → deploys to EKS via Helm
- Prometheus scrapes metrics → Grafana dashboards + alerts
- Logs go to Elasticsearch via Filebeat → Kibana for search

**Key Points to Remember:**
- Know each tool's purpose clearly
- Show how tools connect in a workflow
- Mention security tools (Trivy, Checkov, SonarQube)
- Mention both infrastructure tools and app tools
- Avoid listing tools you have not actually used

**Best Interview Line:**
"I do not just know these tools in isolation — I have built end-to-end workflows where they connect together from code commit to production monitoring."

**Common Follow-Up Questions:**
- Which CI/CD tool do you prefer? → Justify based on experience
- Have you used Jenkins? → Yes/No with honest experience
- What tool do you use for secrets? → AWS Secrets Manager, Vault, or External Secrets

---

### Q9. What is the biggest automation you have implemented?

**Simple Interview Answer:**
The biggest automation I implemented was a fully automated CI/CD pipeline that took a code commit all the way to production deployment with zero manual steps for non-prod environments and a manual approval gate for production. This included automated Docker image build, security scanning, pushing to ECR, Helm chart update, ArgoCD sync, and post-deployment health checks — all triggered by a single Git push.

**Real-Time Example:**
Before: Developers manually built images, SSH'd into servers to deploy, no scanning → 45 minutes per deployment, error-prone.
After: Full pipeline in GitLab CI + ArgoCD → 8 minutes from commit to production, zero manual steps, security scan always runs, automatic rollback on health check failure.

**Key Points to Remember:**
- Quantify time saved or error reduction
- Show the problem before automation
- Explain what the automation does step by step
- Mention security included in automation
- Mention rollback as part of automation

**Best Interview Line:**
"The best automation is one that developers do not even notice — they just push code, and the system handles the rest safely and consistently."

**Common Follow-Up Questions:**
- How did you handle failures in the pipeline? → Fail fast, notify team, rollback
- Did it require team training? → Yes, documented runbooks and did demos
- What was the ROI? → Time saved, fewer incidents, faster releases

---

### Q10. How do you handle communication with developers during infra issues?

**Simple Interview Answer:**
I maintain clear and timely communication during infra issues. I post status updates in a dedicated Slack channel (like #incidents or #deployments) every 15-20 minutes so developers know the status without asking. I explain the issue in simple language — avoiding infrastructure jargon — and give an ETA. After resolution, I share a brief RCA (root cause analysis) so developers understand what happened and what was changed.

**Real-Time Example:**
When EKS nodes were under disk pressure: I posted in Slack — "Kubernetes nodes are experiencing disk pressure. Some pods may restart. We are investigating. ETA: 20 mins." After fix: "Issue resolved — disk pressure cleared. Root cause: container log rotation was not configured. Fix: applied log rotation. Monitoring for 30 mins."

**Key Points to Remember:**
- Never go silent during an incident
- Use simple language for developers
- Set clear ETAs and update if they change
- Always share RCA after resolution
- Create runbooks for recurring issues

**Best Interview Line:**
"During incidents, communication is as important as the fix itself — developers and business teams need to know status, even if the answer is 'we are still investigating'."

**Common Follow-Up Questions:**
- Do you use any incident management tools? → PagerDuty, OpsGenie, or Slack
- How do you prioritize during multi-issue incidents? → Severity-based triage
- Do you do post-mortems? → Yes, blameless post-mortem with action items

---

## SECTION 2: AWS / CLOUD ARCHITECTURE QUESTIONS

---

### Q11. Explain VPC, Subnet, Route Table, NAT Gateway, Internet Gateway.

**Simple Interview Answer:**
- **VPC (Virtual Private Cloud):** A logically isolated network in AWS where you launch your resources. Think of it as your own data center in AWS.
- **Subnet:** A subdivision of the VPC. Public subnets have routes to the internet; private subnets do not.
- **Route Table:** A set of rules (routes) that determine where network traffic is directed. Each subnet is associated with a route table.
- **Internet Gateway (IGW):** Allows resources in public subnets to communicate with the internet. Attached to the VPC.
- **NAT Gateway:** Allows resources in private subnets to make outbound internet requests (e.g., download packages) without being directly reachable from the internet. Placed in public subnet.

**Real-Time Example:**
```
VPC: 10.0.0.0/16
  Public Subnet: 10.0.1.0/24
    - Route Table: 0.0.0.0/0 → Internet Gateway
    - NAT Gateway lives here
    - ALB lives here
  Private Subnet: 10.0.2.0/24
    - Route Table: 0.0.0.0/0 → NAT Gateway
    - EKS worker nodes here
    - RDS here
```

**Key Points to Remember:**
- VPC = isolated network boundary
- Public subnet = has IGW route, internet accessible
- Private subnet = has NAT route, outbound only
- NAT Gateway = in public subnet, serves private subnet outbound traffic
- Route tables define where traffic goes, not security groups

**Best Interview Line:**
"VPC is the network foundation of everything in AWS — getting the subnet, routing, and gateway design right is the difference between a secure architecture and an exposed one."

**Common Follow-Up Questions:**
- Can a private subnet access internet? → Yes, via NAT Gateway (outbound only)
- What is the cost of NAT Gateway? → Per-hour + per-GB data charge, can be expensive
- Can two VPCs communicate? → Yes, via VPC Peering or Transit Gateway

---

### Q12. Difference between public subnet and private subnet.

**Simple Interview Answer:**
A public subnet has a route to the Internet Gateway in its route table, so resources in it can receive inbound traffic from the internet and send outbound traffic. Resources can have public IPs. A private subnet does NOT have a route to the Internet Gateway. Resources in it cannot be directly reached from the internet. For outbound internet access from private subnet, a NAT Gateway (placed in public subnet) is used.

**Real-Time Example:**
- Public Subnet: ALB, NAT Gateway, Bastion Host
- Private Subnet: EKS worker nodes, RDS, ElastiCache
- The ALB in public subnet receives traffic from users → forwards to EKS pods in private subnet
- EKS pods in private subnet → use NAT Gateway to pull images from ECR or download packages

**Key Points to Remember:**
- Public: IGW route exists, can have public IP, internet reachable
- Private: No IGW route, no direct internet access, more secure
- NAT Gateway is the bridge for private subnet outbound traffic
- Databases and app servers always go in private subnet
- Load balancers and bastion hosts go in public subnet

**Best Interview Line:**
"The rule is simple: anything that should never be directly reached from the internet belongs in a private subnet — that is where your real workloads live."

**Common Follow-Up Questions:**
- Can you run a web server in a private subnet? → Yes, but traffic comes through ALB in public subnet
- What is a bastion host? → Jump server in public subnet to SSH into private subnet resources
- Can I move a resource from public to private subnet? → Yes, by changing subnet association

---

### Q13. How do you design a highly available AWS architecture?

**Simple Interview Answer:**
High availability means the system keeps running even if one component fails. I design for HA by: using multiple Availability Zones (AZs) for all critical components, using Auto Scaling Groups for EC2 or EKS node groups, placing the ALB across multiple AZs, using Multi-AZ RDS for database failover, storing static assets in S3 (which is inherently durable), and using Route 53 with health checks for DNS failover.

**Real-Time Example:**
```
Region: us-east-1
  AZ-1 (us-east-1a): EKS nodes, Private Subnet, RDS Primary
  AZ-2 (us-east-1b): EKS nodes, Private Subnet, RDS Standby
  AZ-3 (us-east-1c): EKS nodes, Private Subnet
  ALB spans all 3 AZs → distributes traffic
  If AZ-1 fails → ALB routes to AZ-2, AZ-3 automatically
  RDS fails over from primary to standby in ~60 seconds
```

**Key Points to Remember:**
- Minimum 2 AZs, preferably 3 for critical workloads
- No single point of failure in any tier
- ALB, ASG, Multi-AZ RDS are core HA building blocks
- EKS worker nodes spread across AZs using node affinity
- Use Route 53 health checks for regional failover

**Best Interview Line:**
"High availability is not about preventing failures — it is about designing the system so failures are invisible to the end user."

**Common Follow-Up Questions:**
- What is the difference between HA and DR? → HA = same region automatic failover; DR = cross-region recovery
- What is RTO and RPO? → Recovery Time Objective and Recovery Point Objective
- How do you test HA? → Chaos engineering, terminate instances, simulate AZ failure

---

### Q14. How do you secure workloads inside private subnets?

**Simple Interview Answer:**
Even though private subnets are not directly internet-accessible, I apply multiple layers of security: Security Groups (stateful firewall at instance level), NACLs (stateless firewall at subnet level), IAM roles for least-privilege access, VPC Flow Logs for traffic monitoring, AWS GuardDuty for threat detection, encryption at rest and in transit, and ensuring no public IPs are assigned to private subnet resources.

**Real-Time Example:**
For EKS pods in private subnet:
- Security Group: allow only port 8080 from ALB security group
- No 0.0.0.0/0 inbound rules
- IAM role for pods via IRSA (IAM Roles for Service Accounts) — only permissions they need
- Secrets fetched from Secrets Manager (no hardcoded creds)
- All API calls logged to CloudTrail
- GuardDuty monitors for unusual behavior

**Key Points to Remember:**
- Defense in depth: multiple layers, not just one control
- Security Groups: instance-level, stateful, whitelist approach
- NACLs: subnet-level, stateless, for broad blocks
- IRSA: pod-level AWS permissions without sharing keys
- VPC Flow Logs: visibility into network traffic

**Best Interview Line:**
"Private subnet is the first layer of protection, but I never rely on network isolation alone — every resource has its own IAM boundary, encryption, and monitoring."

**Common Follow-Up Questions:**
- What is IRSA? → IAM Roles for Service Accounts — assigns AWS IAM role to Kubernetes service account
- What is the difference between SG and NACL? → SG is stateful, instance-level; NACL is stateless, subnet-level
- How do you audit access to private resources? → CloudTrail, VPC Flow Logs, GuardDuty

---

### Q15. Explain IAM role vs IAM user vs IAM policy.

**Simple Interview Answer:**
- **IAM User:** A permanent identity for a human or application. Has long-term credentials (access keys, password). Use for human access to AWS Console or CLI.
- **IAM Role:** A temporary identity that can be assumed by AWS services (EC2, EKS, Lambda) or other users. No long-term credentials. Best practice for applications.
- **IAM Policy:** A JSON document that defines permissions — what actions are allowed or denied on which resources. Attached to users, groups, or roles.

**Real-Time Example:**
- IAM User: DevOps engineer John has an IAM user to log into AWS Console
- IAM Role: EKS worker node has an IAM role with permission to pull images from ECR — no access keys stored on the node
- IAM Policy: `AmazonEC2ReadOnlyAccess` policy attached to a role allows EC2 Describe actions only

IRSA example: A pod with role `my-app-role` gets S3 read access via a policy attached to that role — no secrets needed.

**Key Points to Remember:**
- Users = humans, long-term creds, avoid for applications
- Roles = services/applications, temporary credentials via STS
- Policies = permission documents, attached to users/roles/groups
- Always prefer roles over access keys for applications
- Use least privilege principle for all policies

**Best Interview Line:**
"IAM roles with short-lived credentials are always preferred over IAM users with long-term access keys — especially for applications running in cloud."

**Common Follow-Up Questions:**
- What is STS? → Security Token Service — issues temporary credentials when a role is assumed
- What is IRSA? → IAM Role for Service Account in EKS — maps K8s SA to IAM role
- How do you audit IAM usage? → IAM Access Analyzer, CloudTrail, AWS Config

---

### Q16. What is KMS and where have you used it?

**Simple Interview Answer:**
AWS KMS (Key Management Service) is a managed service for creating and managing cryptographic keys used to encrypt data. You can use KMS to encrypt S3 objects, RDS databases, EBS volumes, Secrets Manager secrets, and any custom application data. KMS keys are managed centrally, and you can control who can use or manage each key using key policies.

**Real-Time Example:**
In a fintech project:
- S3 bucket with customer data: encrypted with KMS key (SSE-KMS)
- RDS: encrypted at rest with KMS
- Secrets Manager: secrets encrypted with KMS
- Application: uses KMS to encrypt sensitive fields before storing in DynamoDB
- KMS key policy: only the app's IAM role can `kms:Decrypt`, audit team can only `kms:DescribeKey`

**Key Points to Remember:**
- KMS = centralized key management + encryption
- Customer Managed Keys (CMK) give full control over key rotation and policy
- AWS Managed Keys are simpler but less control
- Key policy controls who can use/manage the key
- Enable automatic annual key rotation for CMKs
- CloudTrail logs every KMS API call

**Best Interview Line:**
"KMS is the encryption backbone in AWS — it ensures that even if someone gets access to raw data, they cannot read it without the key, and every decrypt operation is audited."

**Common Follow-Up Questions:**
- Difference between CMK and AWS Managed Key? → CMK: you manage key policy, rotation; AWS Managed: AWS manages it, less control
- What is envelope encryption? → Data is encrypted with a data key, which is encrypted with the KMS master key
- How do you rotate KMS keys? → Enable automatic rotation (annual) or manual rotation

---

### Q17. How do you manage secrets in AWS?

**Simple Interview Answer:**
I use AWS Secrets Manager as the primary solution for managing secrets. Secrets (DB passwords, API keys, tokens) are stored encrypted in Secrets Manager using KMS. Applications access secrets at runtime via the Secrets Manager API — no secrets are hardcoded in code or stored in environment variables directly. In Kubernetes, I use the External Secrets Operator to sync Secrets Manager secrets into Kubernetes Secrets automatically.

**Real-Time Example:**
```
Flow:
Secrets Manager (secret: /prod/db/password)
     ↓ External Secrets Operator polls
Kubernetes Secret (db-password)
     ↓ mounted as env var
Application Pod reads DB_PASSWORD from env
```
When password is rotated in Secrets Manager, External Secrets Operator syncs the new value automatically. Pods are restarted to pick up the new secret.

**Key Points to Remember:**
- Secrets Manager: stores, rotates, and audits secrets
- Never store secrets in code, Git, or plain env vars
- External Secrets Operator: syncs AWS secrets to K8s secrets
- Use IAM role (IRSA) to allow pods to access Secrets Manager
- Enable secret rotation for DB credentials
- CloudTrail logs all Secrets Manager access

**Best Interview Line:**
"Secrets management is not just about where you store the secret — it is about rotation, access control, and full auditability of who accessed what and when."

**Common Follow-Up Questions:**
- Difference between Secrets Manager and Parameter Store? → Secrets Manager: rotation, cross-account, costs more; Parameter Store: simpler, cheaper, no auto-rotation
- How do you rotate DB secrets? → Secrets Manager auto-rotation with Lambda function
- What if a secret is leaked? → Immediately rotate, revoke exposed credentials, audit access logs

---

### Q18. Difference between ALB and NLB.

**Simple Interview Answer:**
- **ALB (Application Load Balancer):** Works at Layer 7 (HTTP/HTTPS). Understands HTTP headers, paths, hostnames. Supports path-based and host-based routing, WebSocket, gRPC. Used for web applications and microservices.
- **NLB (Network Load Balancer):** Works at Layer 4 (TCP/UDP). Extremely low latency, handles millions of requests per second. Preserves client IP. Used for high-performance, low-latency applications, gaming, IoT, or when you need static IP.

**Real-Time Example:**
- ALB: Route `/api` to backend service, `/` to frontend service — path-based routing for microservices
- NLB: Financial trading platform where ultra-low latency (microseconds) is required, or when you need to expose a service with a static IP for firewall whitelisting

In EKS:
- ALB: Used with AWS Load Balancer Controller for Ingress resources — HTTP routing
- NLB: Used when you need TCP pass-through or static IPs for external clients

**Key Points to Remember:**
- ALB = Layer 7, HTTP-aware, path/host routing, SSL termination
- NLB = Layer 4, TCP/UDP, ultra-low latency, static IP
- ALB: more features for web apps
- NLB: better performance, static Elastic IP
- ALB cannot preserve client IP directly (use X-Forwarded-For header)

**Best Interview Line:**
"Choose ALB when you need smart HTTP routing for microservices; choose NLB when you need raw TCP performance with static IPs and sub-millisecond latency."

**Common Follow-Up Questions:**
- Can ALB do SSL termination? → Yes, ACM certificate attached to ALB listener
- What is GLB (Gateway Load Balancer)? → Layer 3, used for inline network appliances like firewalls
- How do you expose gRPC on ALB? → ALB supports gRPC natively since 2020

---

### Q19. When will you use CloudFront?

**Simple Interview Answer:**
I use CloudFront when I need a CDN (Content Delivery Network) to serve content from edge locations closer to users, reducing latency. Use cases: serving static files from S3, caching API responses, protecting origin from DDoS using AWS Shield, adding WAF for security, HTTPS enforcement, and geo-restriction. CloudFront is also used to reduce load on the origin server.

**Real-Time Example:**
For a fintech frontend app:
- React app static files in S3 → CloudFront serves them from nearest edge location
- CloudFront signed URLs for secure document downloads
- WAF attached to CloudFront for SQL injection, XSS protection
- Cache TTL = 1 day for static assets, 0 for API responses
- Result: page load time reduced from 2.5s to 0.8s for users in India (origin is us-east-1)

**Key Points to Remember:**
- CloudFront = global CDN with 400+ edge locations
- Reduces latency by serving from edge near user
- S3 + CloudFront is the standard pattern for static websites
- Always use HTTPS via ACM certificate on CloudFront
- WAF integration for security at the edge
- Cache behaviors: different TTL for different path patterns

**Best Interview Line:**
"CloudFront is not just a cache — it is the security and performance layer between your users and your origin, handling SSL, WAF, and DDoS protection at the edge."

**Common Follow-Up Questions:**
- How do you invalidate CloudFront cache? → Create invalidation for path patterns like `/*` or `/index.html`
- Can CloudFront be used with ALB as origin? → Yes, set ALB as custom origin
- What is Origin Shield? → Additional caching layer between CloudFront and origin to reduce origin load

---

### Q20. How do you troubleshoot 502/504 errors from ALB?

**Simple Interview Answer:**
- **502 Bad Gateway:** ALB received an invalid response from the target (backend pod/instance). Usually means the app returned an unexpected response or the connection was rejected.
- **504 Gateway Timeout:** ALB did not receive a response from the target within the timeout period.

Troubleshooting steps:
1. Check ALB target group health checks — are targets healthy?
2. Check application logs — is the app throwing errors or hanging?
3. Check pod/instance is running and accepting connections
4. Check security groups — is the ALB SG allowed to reach the target on the right port?
5. Check ALB access logs in S3 for detailed error info
6. For 504: increase ALB idle timeout if app takes longer to respond

**Real-Time Example:**
Got 502 after a new deployment. Checked target group → targets were unhealthy. Checked pod logs → app was failing to start because a required env variable was missing. Fixed env var in ConfigMap, redeployed → pods became healthy → 502 resolved.

**Key Points to Remember:**
- 502 = bad response from target (app error, crash, wrong port)
- 504 = no response within timeout (app too slow, deadlock, overloaded)
- Always check target group health first
- ALB access logs give request-level details
- Security groups between ALB and target are a common cause
- Health check path must return 200 for target to be healthy

**Best Interview Line:**
"502 tells me the backend is responding with garbage; 504 tells me the backend is not responding at all — both point to the application, not the load balancer."

**Common Follow-Up Questions:**
- How do you enable ALB access logs? → S3 bucket + enable access logs on ALB attributes
- What is the default ALB idle timeout? → 60 seconds, configurable up to 4000 seconds
- How do you distinguish ALB error from app error? → ALB logs show error_reason field

---

### Q21. How do you design logging and monitoring in AWS?

**Simple Interview Answer:**
I design a multi-layer observability stack:
- **Metrics:** CloudWatch for AWS services + Prometheus for Kubernetes and app metrics → Grafana dashboards
- **Logs:** Application logs via Fluent Bit/Filebeat → Elasticsearch → Kibana. CloudWatch Logs for AWS service logs.
- **Traces:** AWS X-Ray or Jaeger for distributed tracing
- **Alerts:** Prometheus Alertmanager for K8s alerts, CloudWatch Alarms for AWS services → SNS → PagerDuty/Slack

**Real-Time Example:**
```
App pods → Fluent Bit (DaemonSet) → Elasticsearch → Kibana (search logs)
App pods → Prometheus scrapes /metrics → Grafana dashboards
CloudWatch: RDS, ALB, EKS control plane logs
Alerts: Prometheus rule fires → Alertmanager → Slack #alerts channel
```
For fintech: CloudTrail for all API calls, GuardDuty for threat detection, Config for compliance.

**Key Points to Remember:**
- Three pillars: metrics, logs, traces
- CloudWatch = native AWS monitoring
- Prometheus + Grafana = Kubernetes and app monitoring
- ELK/EFK stack for centralized log management
- Alerts must go to actionable channels (PagerDuty, Slack)
- Retention policies: keep logs per compliance requirements

**Best Interview Line:**
"Monitoring without alerting is just looking at pretty charts — the goal is to detect issues before customers do and respond within minutes."

**Common Follow-Up Questions:**
- How do you handle log retention? → S3 lifecycle for cost, keep 90 days hot in ELK, 1 year in S3
- What is Fluent Bit vs Fluentd? → Fluent Bit is lighter, written in C, better for K8s; Fluentd is more plugins
- How do you monitor RDS? → CloudWatch metrics (CPU, connections, IOPS) + Enhanced Monitoring

---

### Q22. Difference between ECS and EKS.

**Simple Interview Answer:**
- **ECS (Elastic Container Service):** AWS-native container orchestration. Simpler to use. Two launch types: EC2 (you manage nodes) and Fargate (serverless, AWS manages nodes). Less flexibility but lower operational overhead.
- **EKS (Elastic Kubernetes Service):** Managed Kubernetes on AWS. Full Kubernetes API compatibility. More complex but more powerful — supports Helm, custom controllers, multi-cloud portability, and advanced scheduling.

**Real-Time Example:**
- Use ECS Fargate: Simple microservices with no Kubernetes expertise needed. Small team, less operational burden. Good for startups.
- Use EKS: Large-scale microservices, complex scheduling requirements, team has Kubernetes expertise, need Helm/ArgoCD/Istio, or need to be cloud-portable.

In practice: ECS Fargate is easier to start with, EKS gives more control and is industry standard for large orgs.

**Key Points to Remember:**
- ECS = simpler, AWS-only, good for small/medium workloads
- EKS = Kubernetes, complex but powerful, portable
- ECS Fargate = serverless containers (no node management)
- EKS Fargate = serverless pods (AWS manages nodes)
- EKS has stronger ecosystem: Helm, ArgoCD, Istio, etc.
- Cost: ECS Fargate often cheaper for small workloads

**Best Interview Line:**
"ECS is what you use when you want to run containers without thinking about Kubernetes; EKS is what you use when you need the full power of the Kubernetes ecosystem."

**Common Follow-Up Questions:**
- Can you run Spot instances with EKS? → Yes, Karpenter or managed node groups with spot capacity
- What is Fargate profile in EKS? → Runs pods serverlessly on Fargate without managing EC2 nodes
- When would you migrate from ECS to EKS? → When you need Helm, ArgoCD, custom CRDs, or multi-cloud

---

### Q23. How do you expose private services securely?

**Simple Interview Answer:**
To expose private services, I use: ALB with private scheme (internal ALB) for internal service-to-service communication, VPC PrivateLink for exposing services to other VPCs or AWS accounts without traversing the internet, API Gateway (private endpoint) for internal APIs, and Ingress with host-based routing in Kubernetes for internal cluster traffic routing.

**Real-Time Example:**
Payment service in private subnet needs to be called by frontend service in another VPC:
- Create VPC PrivateLink endpoint service on payment service side
- Consumer VPC creates interface endpoint to connect to it
- No traffic goes to internet, all stays within AWS backbone
- Security group on endpoint controls which IPs can connect

For Kubernetes internal services: ClusterIP + service mesh (Istio) for mTLS between services.

**Key Points to Remember:**
- Internal ALB: accessible only within VPC, not from internet
- VPC PrivateLink: expose service across VPCs/accounts without internet
- No public IPs on private services
- Use security groups to restrict even internal access
- VPN or Direct Connect for on-prem to VPC connectivity
- mTLS for service-to-service encryption inside Kubernetes

**Best Interview Line:**
"'Private' means the service is not on the internet — but I still treat every internal connection as potentially hostile and apply authentication, encryption, and least-privilege access."

**Common Follow-Up Questions:**
- What is VPC Peering vs PrivateLink? → Peering: full VPC connectivity; PrivateLink: exposes only a specific service, more secure
- Can internal ALB be accessed from on-prem? → Yes, via VPN or Direct Connect connected to VPC
- What is AWS Private CA? → Private Certificate Authority for issuing TLS certs for internal services

---

### Q24. What is Auto Scaling and how do you configure it?

**Simple Interview Answer:**
Auto Scaling automatically adjusts the number of instances or pods based on demand. In AWS, you configure Auto Scaling Groups (ASG) for EC2 instances with minimum, maximum, and desired capacity. Scaling policies can be: target tracking (maintain a metric at a target value), step scaling (scale in steps based on alarm thresholds), or scheduled scaling (scale at specific times). In Kubernetes, HPA scales pods and Cluster Autoscaler scales nodes.

**Real-Time Example:**
For EKS node group:
```
Min: 2 nodes, Max: 10 nodes, Desired: 3 nodes
Scaling policy: Target tracking — CPU at 60%
When CPU > 60% → add node → Cluster Autoscaler provisions new node
When CPU < 40% → remove node → Cluster Autoscaler drains and removes
```
For pods: HPA scales from 2 to 10 replicas based on CPU utilization.

**Key Points to Remember:**
- ASG: EC2 scaling, has min/max/desired
- Target tracking: simplest, maintain metric at a target
- Step scaling: scale based on CloudWatch alarm thresholds
- Cooldown period: prevent rapid up/down scaling
- Kubernetes: HPA for pods, Cluster Autoscaler/Karpenter for nodes
- Always set max to prevent runaway costs

**Best Interview Line:**
"Auto scaling is not just about handling traffic spikes — it is also about scaling in during off-peak hours to save cost, which is equally important in production."

**Common Follow-Up Questions:**
- What is the difference between scale-out and scale-up? → Scale-out = add more instances; scale-up = bigger instance size
- What is a scaling cooldown? → Time period after a scaling activity before another can happen — prevents thrashing
- How does Karpenter differ from Cluster Autoscaler? → Karpenter provisions nodes directly, faster and more flexible than CA

---

### Q25. How do you reduce cloud cost in production?

**Simple Interview Answer:**
Cost reduction strategies I use: right-sizing EC2/RDS instances based on actual usage metrics, using Spot Instances for non-critical or batch workloads (60-90% cheaper), Reserved Instances or Savings Plans for predictable workloads (up to 72% discount), turning off non-production environments outside business hours, using S3 lifecycle policies to move old data to cheaper storage classes, and using CloudFront to reduce data transfer costs from origin.

**Real-Time Example:**
- Identified 15 oversized EC2 instances using CloudWatch CPU metrics — all were at < 10% CPU → downsized, saving $800/month
- Moved EKS batch jobs to Spot instances via Karpenter → saved 70% on compute
- S3 lifecycle: move objects > 90 days to S3-IA, > 365 days to Glacier → reduced S3 cost by 40%
- Dev environment auto-shutdown at 8 PM, restart at 8 AM → saved $500/month

**Key Points to Remember:**
- Right-sizing: use CloudWatch, Compute Optimizer recommendations
- Spot Instances: for fault-tolerant, stateless workloads
- Reserved/Savings Plans: for stable, 1-3 year commitments
- Auto-scaling: scale in when not needed
- S3 lifecycle: tiered storage for old data
- Unused resources: EBS volumes, Elastic IPs, idle LBs

**Best Interview Line:**
"Cloud cost optimization is a continuous process, not a one-time activity — I treat cost as a metric and monitor it like CPU or memory."

**Common Follow-Up Questions:**
- What is AWS Cost Explorer? → Tool to visualize, analyze, and forecast AWS costs
- What is AWS Compute Optimizer? → Recommends right-sized instances based on actual usage
- How do you tag resources for cost allocation? → Tag by team, env, project → group costs in Cost Explorer

---

## SECTION 3: KUBERNETES / EKS QUESTIONS

---

### Q26. What is Kubernetes?

**Simple Interview Answer:**
Kubernetes is an open-source container orchestration platform that automates deployment, scaling, and management of containerized applications. It groups containers into pods, manages their lifecycle, handles self-healing (restarts failed containers), performs load balancing between pods, scales based on demand, and manages configurations and secrets. It is the industry standard for running containers at scale in production.

**Real-Time Example:**
Without Kubernetes: You run Docker containers manually on VMs. If a container crashes, it stays down until someone restarts it. Scaling requires SSH to each server and running more containers manually.

With Kubernetes: You define desired state (3 replicas of payment-service). Kubernetes ensures 3 pods always run. If one crashes, it restarts it automatically. If CPU > 70%, HPA adds more pods. Rollouts happen with zero downtime.

**Key Points to Remember:**
- Declarative: you define desired state, K8s maintains it
- Self-healing: restarts failed pods, reschedules on healthy nodes
- Horizontal scaling: HPA scales pods automatically
- Service discovery: pods find each other by service name
- Rolling updates: zero-downtime deployments
- EKS = AWS managed Kubernetes control plane

**Best Interview Line:**
"Kubernetes is the operating system for the cloud — it abstracts away infrastructure complexity so developers can focus on applications, not servers."

**Common Follow-Up Questions:**
- What is a control plane? → Master components: API server, etcd, scheduler, controller manager
- What is a worker node? → Where pods actually run: kubelet, kube-proxy, container runtime
- What is etcd? → Distributed key-value store — Kubernetes' source of truth for all cluster state

---

### Q27. Explain Pod, Deployment, ReplicaSet, Service, Ingress.

**Simple Interview Answer:**
- **Pod:** The smallest deployable unit in Kubernetes. Contains one or more containers sharing the same network and storage.
- **ReplicaSet:** Ensures a specified number of pod replicas are running at any time. Rarely used directly.
- **Deployment:** Manages ReplicaSets and provides declarative updates for pods. Use this to deploy applications. Handles rolling updates and rollbacks.
- **Service:** Provides a stable network endpoint (IP/DNS) to access a group of pods. Pods come and go, but Service IP stays the same.
- **Ingress:** An API object that manages external HTTP/HTTPS access to services. Defines routing rules (path-based, host-based) and is implemented by an Ingress Controller.

**Real-Time Example:**
```
User Request
     ↓
Ingress (route /api → api-service)
     ↓
Service (api-service, ClusterIP)
     ↓
Pods (3 replicas of api-app)
     ↑
Deployment manages these pods
     ↑
ReplicaSet ensures 3 replicas always run
```

**Key Points to Remember:**
- Pod = container(s) on same network, ephemeral
- ReplicaSet = desired replica count enforcer
- Deployment = rolling update + rollback manager
- Service = stable endpoint, load balances across pods
- Ingress = HTTP routing rules, SSL termination
- Always use Deployment, not bare ReplicaSet

**Best Interview Line:**
"These five objects are the core building blocks of every Kubernetes application — understanding how they connect is the foundation of everything else."

**Common Follow-Up Questions:**
- Can a pod have multiple containers? → Yes, sidecar pattern (e.g., log shipper next to app container)
- What happens when a pod dies? → Deployment's ReplicaSet creates a new pod to maintain desired count
- What is a headless service? → Service with ClusterIP: None — used for StatefulSets and service discovery

---

### Q28. Difference between ClusterIP, NodePort, and LoadBalancer service.

**Simple Interview Answer:**
- **ClusterIP:** Default service type. Exposes the service only within the cluster. Pods and services inside the cluster can access it by service name. Not accessible from outside.
- **NodePort:** Exposes the service on a static port on every node's IP. Accessible from outside using `<NodeIP>:<NodePort>`. Not recommended for production (exposes ports on nodes).
- **LoadBalancer:** Creates a cloud provider load balancer (AWS ELB) that routes external traffic to the service. Used for production external exposure. Costs money per service (use Ingress for multiple services behind one LB).

**Real-Time Example:**
- Payment API (ClusterIP): only other pods inside cluster need to call it
- Admin dashboard (NodePort): dev environment, quick access from developer's machine
- Frontend web app (LoadBalancer): single service, needs external access, or use Ingress for multiple services behind one ALB

In production on EKS: Use Ingress with AWS Load Balancer Controller → single ALB routes to multiple ClusterIP services → cost-efficient.

**Key Points to Remember:**
- ClusterIP: internal only, default type
- NodePort: external via node IP + port, dev/test only
- LoadBalancer: creates cloud LB, production use, one LB per service (expensive if many services)
- Ingress: HTTP routing rules in front of ClusterIP services, one LB for many services
- Use Ingress + ClusterIP for production web services

**Best Interview Line:**
"In production, you rarely use LoadBalancer service per microservice — instead one Ingress with an ALB routes all external traffic efficiently to ClusterIP services."

**Common Follow-Up Questions:**
- What is ExternalName service? → Maps a service to an external DNS name, like database.example.com
- Can you use NodePort in EKS? → Yes, but not recommended — use ALB Ingress instead
- What port range is NodePort? → 30000–32767

---

### Q29. How does traffic reach a pod from an external user?

**Simple Interview Answer:**
External user → DNS → CloudFront (optional) → ALB → Ingress Controller → Service (ClusterIP) → Pod.

In EKS with AWS Load Balancer Controller:
1. User hits DNS (Route 53) pointing to ALB DNS
2. ALB receives request on port 443 (HTTPS)
3. ALB terminates SSL and forwards to target group (pod IP or node port)
4. AWS Load Balancer Controller registers pod IPs directly in ALB target group (IP mode) or uses NodePort (instance mode)
5. Request reaches the pod

**Real-Time Example:**
```
Browser → https://api.fintech.com
    ↓
Route 53 → ALB DNS (my-alb.us-east-1.elb.amazonaws.com)
    ↓
ALB Listener (HTTPS:443) → Target Group (pod IPs on port 8080)
    ↓
Kubernetes Ingress resource (host: api.fintech.com, path: /)
    ↓
Service (api-service, ClusterIP: 10.96.0.1)
    ↓
Pod (10.0.2.15:8080)
```

**Key Points to Remember:**
- DNS → ALB → Ingress Controller → Service → Pod
- AWS LBC in IP mode: ALB directly targets pod IPs (lower latency)
- Instance mode: ALB targets node IPs via NodePort
- IP mode requires VPC CNI (pods get VPC IPs)
- SSL termination at ALB; pods get HTTP
- Ingress rules define the routing

**Best Interview Line:**
"Every hop in the traffic path is an opportunity to apply security or optimization — SSL at ALB, routing rules at Ingress, and network policies at pod level."

**Common Follow-Up Questions:**
- What is a TargetGroupBinding? → CRD from AWS LBC that maps K8s service to ALB target group
- What is IP mode vs instance mode in ALB? → IP: direct pod targeting; instance: via NodePort on node
- How does ALB know which pods are healthy? → Target group health checks against pod IPs

---

### Q30. What is Ingress Controller?

**Simple Interview Answer:**
An Ingress Controller is a Kubernetes component that watches Ingress resources and configures an actual load balancer (like ALB, Nginx, or Traefik) to implement the routing rules defined in Ingress objects. Without an Ingress Controller, Ingress resources are just YAML definitions with no effect. The controller translates Kubernetes Ingress rules into real load balancer configuration.

**Real-Time Example:**
On EKS, AWS Load Balancer Controller (AWS LBC) is the Ingress Controller:
- You create an Ingress with annotations `kubernetes.io/ingress.class: alb`
- AWS LBC watches this Ingress
- AWS LBC creates/updates an ALB in AWS with listeners, rules, and target groups
- Ingress rule: host `api.example.com`, path `/v1` → service `api-v1:80`
- AWS LBC creates ALB rule: host `api.example.com`, path `/v1` → target group (api-v1 pods)

**Key Points to Remember:**
- Ingress Controller = implementation layer for Ingress objects
- Popular: AWS LBC (for ALB), Nginx Ingress, Traefik, HAProxy
- One Ingress Controller can handle many Ingress resources
- Must install Ingress Controller — it is not built into Kubernetes
- In EKS: use AWS LBC for ALB-backed Ingress
- Ingress class annotation or IngressClass resource selects which controller handles an Ingress

**Best Interview Line:**
"The Ingress resource is just the declaration of intent — the Ingress Controller is what actually makes it happen by configuring the real load balancer."

**Common Follow-Up Questions:**
- Can you have multiple Ingress Controllers? → Yes, using IngressClass to route different Ingresses to different controllers
- What is Nginx Ingress Controller? → Deploys Nginx inside cluster as load balancer, used when not on AWS
- What is the difference between Ingress and Gateway API? → Gateway API is the newer, more expressive successor to Ingress

---

### Q31. How does AWS Load Balancer Controller work in EKS?

**Simple Interview Answer:**
AWS Load Balancer Controller (AWS LBC) is a Kubernetes controller that runs inside the EKS cluster. It watches for Ingress (to create ALBs) and Service type LoadBalancer (to create NLBs) resources. When you create an Ingress with ALB annotations, AWS LBC calls AWS APIs to create an ALB, configure listeners and routing rules, and register pod IPs (or node IPs) as targets. It uses IRSA to get IAM permissions to make AWS API calls.

**Real-Time Example:**
```
1. Install AWS LBC via Helm chart
2. Create IAM role with policy for ALB management
3. Attach IAM role to K8s service account (IRSA)
4. Create Ingress resource with annotation:
   kubernetes.io/ingress.class: alb
   alb.ingress.kubernetes.io/scheme: internet-facing
5. AWS LBC detects Ingress → calls AWS API
6. Creates ALB → listener → target group → registers pod IPs
7. ALB DNS name annotated back on Ingress object
```

**Key Points to Remember:**
- AWS LBC must be installed separately — not in EKS by default
- IRSA: controller uses IAM role (not node role) to call AWS APIs
- Creates ALB for Ingress, NLB for Service type LoadBalancer
- IP mode: pod IPs as targets (requires VPC CNI)
- Instance mode: NodePort-based targeting
- Annotations control ALB behavior (scheme, SSL, target type, etc.)

**Best Interview Line:**
"AWS Load Balancer Controller bridges Kubernetes and AWS — it translates your Ingress YAML into a fully configured ALB with health checks, SSL, and routing rules automatically."

**Common Follow-Up Questions:**
- What IAM permissions does AWS LBC need? → Create/manage ALB, target groups, security groups, WAF
- What is the difference between AWS LBC and Nginx Ingress? → AWS LBC creates AWS-native ALBs; Nginx runs inside cluster
- How do you enable WAF with ALB Ingress? → Add annotation `alb.ingress.kubernetes.io/waf-acl-id`

---

### Q32. How do you deploy an application on EKS?

**Simple Interview Answer:**
Step 1: Containerize the app (Dockerfile → Docker image → push to ECR).
Step 2: Write Kubernetes manifests (Deployment, Service, Ingress) or create Helm chart.
Step 3: Configure kubectl to point to EKS cluster (`aws eks update-kubeconfig`).
Step 4: Apply manifests or install Helm chart.
Step 5: Verify: check pod status, service endpoint, Ingress ALB.
In production: CI/CD pipeline does steps 1-5 automatically.

**Real-Time Example:**
```bash
# Step 1: Build and push image
docker build -t payment-service:v1.0 .
aws ecr get-login-password | docker login --username AWS --password-stdin <ecr-url>
docker push <ecr-url>/payment-service:v1.0

# Step 2-4: Deploy via Helm
helm upgrade --install payment-service ./charts/payment-service \
  --set image.tag=v1.0 \
  --values environments/prod/values.yaml \
  --namespace production

# Step 5: Verify
kubectl get pods -n production
kubectl get ingress -n production
```

**Key Points to Remember:**
- Always use ECR for image storage in AWS
- Use Helm charts for environment-specific configuration
- `aws eks update-kubeconfig` sets up kubectl access
- Namespaces separate environments or teams
- CI/CD automates this entire process
- Readiness/liveness probes should be defined before production deploy

**Best Interview Line:**
"Deploying to EKS is straightforward — the real work is in building the right Helm chart structure, CI/CD pipeline, and observability so every deployment is safe and observable."

**Common Follow-Up Questions:**
- How do you handle image tag versioning? → Semantic versioning or Git SHA — never use `latest` in production
- How do you roll back a bad deployment? → `helm rollback payment-service 1` or `kubectl rollout undo`
- How do you configure kubeconfig for CI/CD? → AWS IAM role + `aws eks update-kubeconfig` in pipeline

---

### Q33. What is ConfigMap and Secret?

**Simple Interview Answer:**
- **ConfigMap:** Stores non-sensitive configuration data as key-value pairs. Used for environment variables, config files, command-line arguments. Data is stored in plain text.
- **Secret:** Stores sensitive data like passwords, API keys, TLS certs. Data is base64-encoded (NOT encrypted by default in etcd unless encryption is enabled). Must enable etcd encryption or use external secrets management for production.

**Real-Time Example:**
```yaml
# ConfigMap
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  DB_HOST: "rds.us-east-1.amazonaws.com"
  LOG_LEVEL: "INFO"
  MAX_CONNECTIONS: "50"

# Secret (base64 encoded values)
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
data:
  DB_PASSWORD: cGFzc3dvcmQxMjM=  # base64 of "password123"
```
In production: Use External Secrets Operator to sync from AWS Secrets Manager — don't store real secrets in K8s Secret YAML in Git.

**Key Points to Remember:**
- ConfigMap: non-sensitive config, plain text
- Secret: sensitive data, base64 encoded
- Base64 ≠ encryption — anyone with kubectl access can decode it
- Enable etcd encryption at rest for K8s Secrets
- Better: External Secrets Operator + AWS Secrets Manager
- Never commit Secret YAML with real values to Git

**Best Interview Line:**
"Kubernetes Secrets are a starting point, not a security solution — in production, I always back them with AWS Secrets Manager and External Secrets Operator for proper encryption, rotation, and audit."

**Common Follow-Up Questions:**
- How do you mount ConfigMap as a file? → Volume mount with ConfigMap as source
- What is External Secrets Operator? → K8s controller that syncs secrets from external stores (AWS SM, Vault) into K8s Secrets
- What is Sealed Secrets? → Encrypts secrets so they can be safely stored in Git

---

### Q34. Difference between PV and PVC.

**Simple Interview Answer:**
- **PersistentVolume (PV):** A piece of storage in the cluster provisioned by an admin or dynamically by a StorageClass. It is a cluster-level resource — like a disk.
- **PersistentVolumeClaim (PVC):** A request for storage by a pod. A pod says "I need 10Gi of storage" via a PVC, and Kubernetes binds it to a matching PV.

Think of PV as the actual storage disk, and PVC as the claim ticket to get that disk.

**Real-Time Example:**
```
StorageClass: gp3 (EBS SSD)
     ↓ PVC requests 20Gi
PVC: my-data-pvc (20Gi, ReadWriteOnce)
     ↓ dynamic provisioning
PV: pvc-abc123 (20Gi EBS volume created automatically)
     ↓ mounted
Pod: database-pod mounts /data using the PVC
```

When pod is deleted, PVC remains (data is safe). Only when PVC is deleted does PV get released.

**Key Points to Remember:**
- PV = actual storage (EBS, EFS, NFS)
- PVC = pod's storage request
- StorageClass enables dynamic provisioning (auto-create PV on PVC request)
- Access modes: ReadWriteOnce (one node), ReadOnlyMany, ReadWriteMany (EFS)
- Reclaim policy: Retain (keep data), Delete (delete when PVC deleted)
- EBS = ReadWriteOnce; EFS = ReadWriteMany (multi-pod)

**Best Interview Line:**
"PVC decouples the pod from the storage implementation — the pod just asks for storage, and the cluster decides where and how to provide it."

**Common Follow-Up Questions:**
- What is a StorageClass? → Defines storage type and provisioner (e.g., aws-ebs with gp3)
- What is the difference between EBS and EFS in Kubernetes? → EBS: block storage, one pod at a time; EFS: file storage, multiple pods simultaneously
- What happens to PVC when a pod is deleted? → PVC persists — data is safe until PVC itself is deleted

---

### Q35. How do you use EFS or EBS with Kubernetes?

**Simple Interview Answer:**
- **EBS (Elastic Block Store):** Use with EBS CSI Driver. Good for databases, single-pod storage. Access mode: ReadWriteOnce (one node at a time). Automatically creates EBS volumes when a PVC is created with `storageClass: gp2/gp3`.
- **EFS (Elastic File System):** Use with EFS CSI Driver. Good for shared storage — multiple pods can read/write simultaneously. Access mode: ReadWriteMany. Use for shared logs, ML model files, shared config files.

**Real-Time Example:**
EBS for MySQL database pod:
```yaml
storageClassName: gp3
accessModes: [ReadWriteOnce]
resources: { requests: { storage: 50Gi } }
```

EFS for shared log directory (multiple pods):
```yaml
storageClassName: efs-sc
accessModes: [ReadWriteMany]
resources: { requests: { storage: 10Gi } }
```
Multiple pods can write to same EFS mount simultaneously — ideal for shared uploads or ML training data.

**Key Points to Remember:**
- EBS CSI Driver: install via add-on in EKS
- EFS CSI Driver: install separately
- EBS: fast (SSD), single-node access, per-AZ
- EFS: NFS-based, multi-node, multi-AZ, slightly more latency
- EBS good for databases; EFS good for shared content
- IRSA required for CSI drivers to manage AWS storage resources

**Best Interview Line:**
"EBS is the right choice when your pod owns its data exclusively; EFS is the right choice when multiple pods need to share the same files simultaneously."

**Common Follow-Up Questions:**
- What is a CSI driver? → Container Storage Interface — standardized way for K8s to talk to storage systems
- Can EBS be used across AZs? → No, EBS is AZ-bound; for cross-AZ, use EFS or replicate
- What is EFS throughput mode? → Bursting or Provisioned — choose Provisioned for consistent high throughput

---

### Q36. What is HPA?

**Simple Interview Answer:**
HPA (Horizontal Pod Autoscaler) automatically scales the number of pod replicas up or down based on observed metrics — typically CPU or memory utilization, but can also use custom metrics. You define a target metric value (e.g., 70% CPU), a minimum replica count, and a maximum replica count. HPA checks metrics every 15 seconds and scales pods accordingly.

**Real-Time Example:**
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: api-deployment
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```
Traffic spike → CPU goes above 70% → HPA adds pods → CPU drops → HPA scales back down to minReplicas.

**Key Points to Remember:**
- HPA scales pods (not nodes — that is Cluster Autoscaler/Karpenter)
- Requires metrics-server installed in cluster
- Default metric: CPU/memory utilization
- Custom metrics: requests per second, queue depth (via KEDA)
- Scale-up is fast; scale-down has a stabilization window to avoid flapping
- Min replicas should be > 1 for HA

**Best Interview Line:**
"HPA is the reactive layer of Kubernetes scaling — it watches your application load in real time and automatically adjusts capacity to match demand."

**Common Follow-Up Questions:**
- What is VPA? → Vertical Pod Autoscaler — adjusts CPU/memory requests, not replica count
- What is KEDA? → Kubernetes Event-Driven Autoscaler — scales based on events like SQS queue depth
- What happens if all nodes are full when HPA tries to add pods? → Pods go Pending → Cluster Autoscaler adds a node

---

### Q37. What is Cluster Autoscaler or Karpenter?

**Simple Interview Answer:**
Both automatically scale the number of worker nodes in Kubernetes:
- **Cluster Autoscaler (CA):** Works with AWS Auto Scaling Groups. When pods are Pending (no room), CA increases ASG desired count to add nodes. When nodes are underutilized, CA removes them. Slower, works within pre-defined node groups.
- **Karpenter:** AWS-native node provisioner. Directly calls EC2 API to provision the exact right instance type for the pending pod's requirements. Faster (30s vs 3-5 min for CA), more flexible, can mix instance types and use Spot instances more efficiently.

**Real-Time Example:**
Karpenter:
- Pod needs 4 CPU, 8GB RAM
- Karpenter finds cheapest EC2 instance that fits (e.g., m5.xlarge)
- Provisions it in ~30 seconds
- Taints idle nodes and terminates them when empty

Cluster Autoscaler:
- Pod pending → CA scales ASG from 3 to 4 nodes
- Uses pre-configured instance type (e.g., all m5.xlarge)
- Takes 3-5 minutes

**Key Points to Remember:**
- Both solve node scaling — different approaches
- CA: older, ASG-based, slower, needs separate node groups per instance type
- Karpenter: newer, direct EC2 provisioning, faster, smarter bin-packing
- Karpenter is AWS recommended for EKS
- Both work with HPA — HPA scales pods, these scale nodes
- Spot instance integration is much better in Karpenter

**Best Interview Line:**
"Karpenter replaced Cluster Autoscaler in my EKS setups — it provisions nodes in 30 seconds, picks the optimal instance type automatically, and dramatically reduces compute costs through smart bin-packing."

**Common Follow-Up Questions:**
- Can CA and Karpenter run together? → Not recommended, they conflict over node management
- What is a NodePool in Karpenter? → Defines constraints for nodes Karpenter can provision
- How does Karpenter handle Spot interruptions? → Automatically provisions a replacement node before Spot is reclaimed

---

### Q38. How do you troubleshoot a pod in CrashLoopBackOff?

**Simple Interview Answer:**
CrashLoopBackOff means the pod starts, crashes, and Kubernetes keeps restarting it. Troubleshooting steps:
1. `kubectl describe pod <pod-name>` — check Events section for clues
2. `kubectl logs <pod-name> --previous` — get logs from the last crashed instance
3. Check exit code — OOMKilled (137) = memory limit hit; non-zero exit = app error
4. Check environment variables, secrets, ConfigMaps are correctly mounted
5. Check liveness probe — if misconfigured, it kills pod prematurely
6. Check resource limits — pod may be OOMKilled if memory limit is too low

**Real-Time Example:**
Pod in CrashLoopBackOff. `kubectl logs pod/api --previous` showed:
```
Error: Cannot connect to database: ECONNREFUSED 10.0.2.5:5432
```
Root cause: DB_HOST env variable pointed to wrong IP. Secret had been updated but pod was using old ConfigMap. Fixed ConfigMap, restarted pod — issue resolved.

**Key Points to Remember:**
- `kubectl logs --previous` for crashed pod logs
- `kubectl describe pod` for Events and container state
- Exit code 137 = OOMKilled (increase memory limit)
- Exit code 1 = application error (check app logs)
- Check: env vars, secrets, config files, health probes
- `kubectl exec -it pod -- sh` to debug interactively (if pod can start)

**Best Interview Line:**
"CrashLoopBackOff is almost always an application issue, not a Kubernetes issue — `kubectl logs --previous` shows the crash reason 90% of the time."

**Common Follow-Up Questions:**
- What is the difference between CrashLoopBackOff and OOMKilled? → CrashLoopBackOff is the state; OOMKilled is one cause (exit 137)
- What if logs show nothing? → App crashed before logging; check init containers, startup probe
- How do you debug if you can't exec into the pod? → Use ephemeral debug container: `kubectl debug pod/<name> --image=busybox`

---

### Q39. How do you check pod logs?

**Simple Interview Answer:**
```bash
# Basic log check
kubectl logs <pod-name> -n <namespace>

# Previous container logs (for crashed pods)
kubectl logs <pod-name> --previous

# Follow logs in real-time
kubectl logs -f <pod-name>

# Specific container in multi-container pod
kubectl logs <pod-name> -c <container-name>

# Last 100 lines
kubectl logs <pod-name> --tail=100

# Logs since last 1 hour
kubectl logs <pod-name> --since=1h
```

**Real-Time Example:**
During production incident:
```bash
# 1. Check which pods are having issues
kubectl get pods -n production | grep -v Running

# 2. Check logs of problematic pod
kubectl logs payment-service-abc123 -n production --tail=200

# 3. If pod restarted, check previous logs
kubectl logs payment-service-abc123 -n production --previous

# 4. For all pods in a deployment
kubectl logs -l app=payment-service -n production --tail=50
```
For historical logs: Query Kibana/Elasticsearch where Fluent Bit has shipped all container logs.

**Key Points to Remember:**
- `--previous` flag: logs from last crashed container instance
- `-f` flag: stream logs live
- `-l` flag: logs from all pods matching a label selector
- Container logs are ephemeral — use Fluent Bit to ship to ELK for long-term storage
- `kubectl describe pod` also shows recent events
- In production: always use centralized logging, not just kubectl logs

**Best Interview Line:**
"kubectl logs is great for quick debugging, but in production I rely on Kibana where all container logs are centrally stored, searchable, and available even after pods are gone."

**Common Follow-Up Questions:**
- How long are pod logs retained? → Until container is restarted or node runs low on disk — always ship to central store
- Can you get logs from a completed/deleted pod? → Only if shipped to central logging before deletion
- How do you aggregate logs from all replicas? → `-l app=my-app` selector or Kibana query by pod label

---

### Q40. How do you perform rolling update and rollback?

**Simple Interview Answer:**
Rolling update gradually replaces old pods with new pods. Configured via `spec.strategy.type: RollingUpdate` with `maxUnavailable` (how many pods can be unavailable) and `maxSurge` (how many extra pods can be created during update). Rollback restores the previous ReplicaSet.

```bash
# Update image (triggers rolling update)
kubectl set image deployment/api api=my-api:v2.0

# Watch rollout progress
kubectl rollout status deployment/api

# Rollback to previous version
kubectl rollout undo deployment/api

# Rollback to specific revision
kubectl rollout undo deployment/api --to-revision=3

# Check rollout history
kubectl rollout history deployment/api
```

**Real-Time Example:**
Deploy v2.0 → v2.0 has a bug → error rate spikes:
```bash
kubectl rollout undo deployment/payment-service -n production
# Kubernetes immediately starts replacing v2.0 pods with v1.0 pods
# Takes ~2 minutes, zero downtime
# Grafana error rate drops back to normal
```
In production with Helm: `helm rollback payment-service 5` (rolls back to revision 5).

**Key Points to Remember:**
- maxUnavailable: 0 = zero downtime (recommended for prod)
- maxSurge: 1 = one extra pod during update
- Rollback is fast — just switches ReplicaSet pointer
- Deployment keeps last 10 revisions by default (revisionHistoryLimit)
- Helm rollback also updates Helm release history
- Always watch rollout with `kubectl rollout status` during deployment

**Best Interview Line:**
"Rolling update with maxUnavailable: 0 is my standard for production — new pods come up healthy before old ones are removed, guaranteeing zero downtime."

**Common Follow-Up Questions:**
- How is rolling update different from recreate strategy? → Recreate: kills all old pods first, then creates new ones (has downtime); RollingUpdate: gradual, no downtime
- How do readiness probes affect rolling update? → New pod only receives traffic after readiness probe passes — prevents routing to unhealthy pods
- What is the default rolling update behavior? → maxUnavailable: 25%, maxSurge: 25%

---

### Q41. What are requests and limits?

**Simple Interview Answer:**
- **Requests:** The minimum CPU/memory guaranteed to the container. Kubernetes uses this for scheduling decisions — it places the pod on a node that has at least this much free capacity.
- **Limits:** The maximum CPU/memory the container can use. If exceeded, CPU is throttled; if memory limit is exceeded, the container is OOMKilled (killed and restarted).

**Real-Time Example:**
```yaml
resources:
  requests:
    memory: "256Mi"
    cpu: "250m"
  limits:
    memory: "512Mi"
    cpu: "500m"
```
- This pod needs at least 256Mi memory and 0.25 CPU to be scheduled
- If app uses more than 512Mi memory → OOMKilled
- If app uses more than 500m CPU → CPU is throttled (not killed)
- Scheduler looks for a node with at least 256Mi free memory and 250m free CPU

**Key Points to Remember:**
- Requests = guaranteed minimum, used for scheduling
- Limits = hard maximum
- CPU limit exceeded → throttled (slowed down, not killed)
- Memory limit exceeded → OOMKilled (pod restarts)
- Always set both requests and limits in production
- Setting requests too low → pod gets scheduled but performs poorly
- Setting limits too low → unnecessary OOMKills

**Best Interview Line:**
"Getting requests and limits right is crucial — requests too low causes noisy-neighbor problems; limits too low causes OOMKills; limits much higher than requests causes resource waste."

**Common Follow-Up Questions:**
- What is QoS class in Kubernetes? → Guaranteed (req=limit), Burstable (req<limit), BestEffort (no req/limit)
- What happens if no limits are set? → Pod can consume all node resources, starving other pods
- What is 250m CPU? → 250 millicores = 0.25 of one CPU core

---

### Q42. What happens if a pod exceeds CPU or memory limit?

**Simple Interview Answer:**
- **CPU Limit Exceeded:** CPU is throttled. The container is rate-limited and cannot use more than its CPU limit. The application slows down but the pod keeps running. This often causes latency spikes.
- **Memory Limit Exceeded:** The container is OOMKilled (Out Of Memory Killed). Kubernetes sends SIGKILL to the container process. The pod restarts (CrashLoopBackOff if it keeps happening). This is more severe than CPU throttling.

**Real-Time Example:**
Memory leak in Java app:
- Memory limit: 512Mi
- App starts leaking memory, reaching 512Mi
- Kubernetes OOMKills the container → pod restarts
- `kubectl describe pod app-123` shows: `OOMKilled` in container state
- Fix: increase memory limit to 1Gi AND fix the memory leak in code

CPU throttling in API:
- CPU limit: 200m, app needs 500m during peak
- API responses slow from 50ms to 800ms
- Fix: increase CPU limit to 500m or optimize the code

**Key Points to Remember:**
- Memory exceeded → OOMKilled → pod restarts → visible as CrashLoopBackOff
- CPU exceeded → throttled → application slows → no restart
- OOMKilled shows in `kubectl describe pod` under container state
- CPU throttling visible in Grafana container CPU throttling metric
- Fix: increase limits OR fix the app (memory leak, CPU-intensive code)
- LimitRange: set default requests/limits at namespace level

**Best Interview Line:**
"OOMKilled is Kubernetes' way of protecting other pods on the same node — when an app exceeds its memory limit, it is killed to prevent it from stealing memory from neighbors."

**Common Follow-Up Questions:**
- How do you identify OOMKilled pods? → `kubectl describe pod` shows `OOMKilled` in `Last State`
- How do you find right memory limit? → Monitor with no limits in staging, set limit at 1.5x observed max
- What is memory eviction? → Node-level: kubelet evicts pods when node memory is low, independent of limits

---

### Q43. What is namespace and why do we use it?

**Simple Interview Answer:**
A namespace is a logical partition within a Kubernetes cluster. It provides a scope for names — two deployments in different namespaces can have the same name without conflict. Namespaces are used to separate teams, environments, or applications within the same cluster. Resource quotas and RBAC can be applied per namespace.

**Real-Time Example:**
```
Cluster: eks-production
  Namespace: frontend-team    → react-app, nginx
  Namespace: backend-team     → api-service, payment-service
  Namespace: monitoring       → prometheus, grafana, alertmanager
  Namespace: logging          → elasticsearch, kibana, fluent-bit
  Namespace: kube-system      → aws-load-balancer-controller, coredns
```
Each team manages their own namespace. RBAC: frontend team has `deploy` access only to `frontend-team` namespace. They cannot touch `backend-team` resources.

**Key Points to Remember:**
- Default namespaces: `default`, `kube-system`, `kube-public`
- Not all resources are namespaced (Nodes, PVs, StorageClass are cluster-wide)
- ResourceQuota: limit total CPU/memory per namespace
- LimitRange: set default requests/limits per namespace
- Network Policy: control traffic between namespaces
- Namespace is NOT a security boundary (use separate clusters for strict isolation)

**Best Interview Line:**
"Namespaces give us organizational boundaries and access control within a cluster — but for true security isolation between teams or environments, separate clusters are the stronger choice."

**Common Follow-Up Questions:**
- Can pods in different namespaces communicate? → Yes by default, unless Network Policies block it
- How do you reference a service in another namespace? → `service-name.namespace.svc.cluster.local`
- What is the kube-system namespace? → Reserved for Kubernetes system components

---

### Q44. How do you secure Kubernetes workloads?

**Simple Interview Answer:**
I use defense-in-depth for Kubernetes security: RBAC for access control, Network Policies for pod-to-pod traffic control, Pod Security Standards (or Pod Security Admission) to prevent privileged containers, image scanning with Trivy, Secrets managed via External Secrets Operator (not plain K8s Secrets), IRSA for AWS permissions, TLS everywhere (mTLS with service mesh), resource limits to prevent DoS, and regular cluster updates.

**Real-Time Example:**
For a fintech EKS cluster:
- RBAC: developers can only `get/list/watch` in their namespace — no `delete` or `exec`
- Network Policy: payment-service only accepts traffic from api-gateway namespace
- Pod Security: `securityContext: runAsNonRoot: true, readOnlyRootFilesystem: true`
- Image scanning: Trivy in CI pipeline blocks deployment if CRITICAL CVEs found
- IRSA: each pod has its own IAM role with minimal permissions
- Falco: runtime security monitoring for anomalous behavior

**Key Points to Remember:**
- RBAC: who can do what in the cluster
- Network Policy: which pods can talk to which pods
- Pod Security Standards: prevent privileged, root containers
- Image scanning: no CRITICAL vulnerabilities in production
- IRSA: pod-level AWS permissions, not node-level
- Falco/Sysdig: runtime threat detection
- Regular CVE patches: keep node AMI and K8s version updated

**Best Interview Line:**
"Kubernetes security is layered — network perimeter, access control, workload security, and runtime monitoring all work together, because any single layer can be bypassed."

**Common Follow-Up Questions:**
- What is Pod Security Admission? → Kubernetes built-in admission controller replacing Pod Security Policy
- What is Falco? → Runtime security tool that detects anomalous container behavior
- How do you prevent privilege escalation? → `allowPrivilegeEscalation: false` in securityContext

---

### Q45. What is RBAC in Kubernetes?

**Simple Interview Answer:**
RBAC (Role-Based Access Control) is the authorization mechanism in Kubernetes that controls who can perform which actions on which resources. It uses four objects:
- **Role:** Defines permissions within a namespace (e.g., can read pods in `production` namespace)
- **ClusterRole:** Defines permissions cluster-wide (e.g., can read nodes)
- **RoleBinding:** Binds a Role to a user/group/service account in a namespace
- **ClusterRoleBinding:** Binds a ClusterRole to a user cluster-wide

**Real-Time Example:**
```yaml
# Role: developer can only view pods in production namespace
kind: Role
rules:
- apiGroups: [""]
  resources: ["pods", "pods/log"]
  verbs: ["get", "list", "watch"]

# RoleBinding: attach role to developer user
kind: RoleBinding
subjects:
- kind: User
  name: john-developer
roleRef:
  kind: Role
  name: pod-reader
```
Result: John can `kubectl get pods -n production` but cannot `kubectl delete pod` or access any other namespace.

**Key Points to Remember:**
- Principle of least privilege: give only what is needed
- Verbs: get, list, watch, create, update, patch, delete
- Role = namespace-scoped; ClusterRole = cluster-scoped
- Service accounts: pods use SA, bind RBAC to SA for pod permissions
- Audit RBAC regularly — remove unused permissions
- `kubectl auth can-i delete pods --as john` to test permissions

**Best Interview Line:**
"RBAC in Kubernetes follows the same principle as IAM in AWS — least privilege. Developers should be able to see what they need, but never touch what they do not."

**Common Follow-Up Questions:**
- What is a service account? → Identity for a pod; RBAC can be applied to it
- How do you check what a user can do? → `kubectl auth can-i --list --as <username>`
- What is aggregated ClusterRole? → Combine multiple ClusterRoles into one using label selectors

---
