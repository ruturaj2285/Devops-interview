# Helm + Helmfile — End to End Guide

## What Problem Are We Solving?

You have 5 microservices and 3 environments (dev, staging, prod).

Without Helm you need separate Kubernetes YAML files for each combination:

```
auth-service-dev.yaml
auth-service-staging.yaml
auth-service-prod.yaml
payment-service-dev.yaml
payment-service-staging.yaml
payment-service-prod.yaml
... and so on
```

**5 services × 3 environments × 5 yaml files = 75 files** — all 99% identical.

Change one thing like CPU limit → edit 75 files. You will make mistakes.

**Helm solves this with a template + variables approach.**

---

## What is Helm?

Helm is a fill-in-the-blanks system for Kubernetes.

- Write the template **once**
- Provide small config files per service and per environment
- Helm assembles the final Kubernetes YAML automatically

Think of it like a Word document template:
```
Dear {{ name }},
Your order {{ order_id }} has shipped.
```
You fill in `name` and `order_id` per customer. You don't rewrite the whole letter.

---

## What is Helmfile?

Helmfile manages **multiple Helm releases together**.

Instead of running 5 separate `helm install` commands manually, Helmfile runs all of them with one command:

```bash
helmfile -e dev apply
```

---

## Repo Structure

```
helm-poc/
├── charts/
│   └── generic-service/          ← ONE chart reused by all 5 services
│       ├── Chart.yaml            ← chart name + version
│       ├── values.yaml           ← default fallback values
│       └── templates/
│           ├── deployment.yaml   ← uses {{ .Values.xxx }} placeholders
│           ├── service.yaml
│           └── configmap.yaml
├── services/                     ← 5 files, one per microservice
│   ├── auth-service.yaml
│   ├── payment-service.yaml
│   ├── notification-service.yaml
│   ├── user-service.yaml
│   └── order-service.yaml
├── envs/                         ← 3 files, one per environment
│   ├── dev.yaml
│   ├── staging.yaml
│   └── prod.yaml
└── helmfile.yaml                 ← master file that wires everything together
```

**Total: 1 chart + 5 service files + 3 env files = 9 files** instead of 75.

---

## How Values Are Merged

There are 3 layers. Each layer overrides the one above it.

```
charts/generic-service/values.yaml   ← Layer 1: lowest priority (defaults)
        +
services/auth-service.yaml           ← Layer 2: overrides defaults
        +
envs/dev.yaml                        ← Layer 3: highest priority (wins everything)
        =
FINAL CONFIG → fed into templates
```

### Rule
`values.yaml` is used **only when nobody else sets that value**. It is the safety net.

---

## File by File Explanation

### `charts/generic-service/Chart.yaml`
Identifies the chart and its version.
```yaml
apiVersion: v2
name: generic-service
version: 1.2.0
```

---

### `charts/generic-service/values.yaml`
Default fallback values. Used when a service or env file does not override a value.
```yaml
appName: my-service
replicaCount: 1
image:
  repository: nginx
  tag: "latest"
  pullPolicy: IfNotPresent
service:
  port: 80
  targetPort: 8080
resources:
  requests:
    cpu: "100m"
    memory: "128Mi"
  limits:
    cpu: "200m"
    memory: "256Mi"
env:
  APP_ENV: "dev"
  LOG_LEVEL: "info"
```

---

### `charts/generic-service/templates/deployment.yaml`
Template with placeholders. Helm fills these in at deploy time.
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Values.appName }}
spec:
  replicas: {{ .Values.replicaCount }}
  template:
    spec:
      containers:
        - name: {{ .Values.appName }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          imagePullPolicy: {{ .Values.image.pullPolicy }}
          ports:
            - containerPort: {{ .Values.service.targetPort }}
          envFrom:
            - configMapRef:
                name: {{ .Values.appName }}-config
          resources:
            requests:
              cpu: {{ .Values.resources.requests.cpu }}
              memory: {{ .Values.resources.requests.memory }}
            limits:
              cpu: {{ .Values.resources.limits.cpu }}
              memory: {{ .Values.resources.limits.memory }}
```

---

### `charts/generic-service/templates/service.yaml`
Exposes the app inside the cluster.
```yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ .Values.appName }}
spec:
  selector:
    app: {{ .Values.appName }}
  ports:
    - protocol: TCP
      port: {{ .Values.service.port }}
      targetPort: {{ .Values.service.targetPort }}
  type: ClusterIP
```

---

### `charts/generic-service/templates/configmap.yaml`
Loops over the `env` block and creates environment variables for the container.
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ .Values.appName }}-config
data:
  {{- range $key, $value := .Values.env }}
  {{ $key }}: {{ $value | quote }}
  {{- end }}
```

---

### `services/auth-service.yaml`
What makes auth-service unique — its image, port, and env vars.
```yaml
appName: auth-service
image:
  repository: myregistry/auth-service
  tag: "v3.1.0"
service:
  port: 80
  targetPort: 9001
env:
  APP_ENV: "production"
  LOG_LEVEL: "warn"
  SERVICE_NAME: "auth-service"
```

---

### `envs/dev.yaml`
Dev environment settings — low replicas, low resources.
```yaml
replicaCount: 1
resources:
  requests:
    cpu: "100m"
    memory: "128Mi"
  limits:
    cpu: "200m"
    memory: "256Mi"
```

### `envs/prod.yaml`
Prod environment settings — high replicas, high resources.
```yaml
replicaCount: 3
resources:
  requests:
    cpu: "500m"
    memory: "512Mi"
  limits:
    cpu: "1000m"
    memory: "1Gi"
```

---

### `helmfile.yaml`
The master file. Registers environments and lists all 5 services.

```yaml
environments:
  dev:
    values:
      - envs/dev.yaml
  staging:
    values:
      - envs/staging.yaml
  prod:
    values:
      - envs/prod.yaml

releases:
  - name: auth-service
    chart: ./charts/generic-service
    values:
      - services/auth-service.yaml
      - envs/{{ .Environment.Name }}.yaml   # ← replaced with dev/staging/prod at runtime

  - name: payment-service
    chart: ./charts/generic-service
    values:
      - services/payment-service.yaml
      - envs/{{ .Environment.Name }}.yaml

  # ... same for all 5 services
```

`{{ .Environment.Name }}` is replaced by whatever you pass in `-e`:
- `helmfile -e dev apply` → uses `envs/dev.yaml`
- `helmfile -e prod apply` → uses `envs/prod.yaml`

---

## Real Example — auth-service on dev

### Input: 3 files merged together

| Field | values.yaml | auth-service.yaml | dev.yaml | Final Value |
|---|---|---|---|---|
| `appName` | `my-service` | `auth-service` | — | **auth-service** |
| `replicaCount` | `1` | — | `1` | **1** |
| `image.repository` | `nginx` | `myregistry/auth-service` | — | **myregistry/auth-service** |
| `image.tag` | `latest` | `v3.1.0` | — | **v3.1.0** |
| `image.pullPolicy` | `IfNotPresent` | — | — | **IfNotPresent** |
| `service.targetPort` | `8080` | `9001` | — | **9001** |
| `resources.requests.cpu` | `100m` | — | `100m` | **100m** |
| `resources.limits.cpu` | `200m` | — | `200m` | **200m** |
| `env.APP_ENV` | `dev` | `production` | — | **production** |
| `env.LOG_LEVEL` | `info` | `warn` | — | **warn** |
| `env.SERVICE_NAME` | — | `auth-service` | — | **auth-service** |

### Output: 3 Kubernetes files generated

**deployment.yaml (final)**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: auth-service
spec:
  replicas: 1
  containers:
    - name: auth-service
      image: myregistry/auth-service:v3.1.0
      imagePullPolicy: IfNotPresent
      containerPort: 9001
      resources:
        requests:
          cpu: 100m
          memory: 128Mi
        limits:
          cpu: 200m
          memory: 256Mi
```

**service.yaml (final)**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: auth-service
spec:
  port: 80
  targetPort: 9001
  type: ClusterIP
```

**configmap.yaml (final)**
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: auth-service-config
data:
  APP_ENV: "production"
  LOG_LEVEL: "warn"
  SERVICE_NAME: "auth-service"
```

The deployment reads the ConfigMap and injects all 3 keys as environment variables into the container automatically.

---

## How to Deploy

### Deploy all 5 services to dev
```bash
helmfile -e dev apply
```

### Deploy all 5 services to prod
```bash
helmfile -e prod apply
```

### Deploy only one service
```bash
helmfile -e prod apply --selector name=auth-service
```

### Dry run — see what will change before applying
```bash
helmfile -e dev diff
```

### See final rendered YAML without applying
```bash
helmfile -e dev template
```

### Check status of all releases
```bash
helmfile -e prod status
```

### Delete everything from dev
```bash
helmfile -e dev destroy
```

---

## Verify After Deploy

```bash
# see all 5 pods running
kubectl get pods

# see all 5 services
kubectl get services

# see all 5 configmaps
kubectl get configmaps

# see details of one pod
kubectl describe pod auth-service
```

---

## Install Helmfile

```bash
# Mac
brew install helmfile

# Linux
wget https://github.com/helmfile/helmfile/releases/download/v0.162.0/helmfile_linux_amd64.tar.gz
tar -xzf helmfile_linux_amd64.tar.gz
sudo mv helmfile /usr/local/bin/
```

---

## Summary

| | Without Helm | With Helm + Helmfile |
|---|---|---|
| Files to maintain | 75 | 9 |
| Change CPU for all services | Edit 75 files | Edit 1 env file |
| Add new service | Create 15 new files | Create 1 values file |
| Deploy all to dev | Run 5 commands | Run 1 command |
| Reproducible deploy | Hope you remember | chart v1.2.0 + image v3.1.0 = exact same every time |

**One line:** Write the template once, provide small config files per service and per environment, Helmfile deploys everything with one command.

---

## How helmfile.yaml Works — Line by Line

### Part 1 — `environments` block

```yaml
environments:
  dev:
    values:
      - envs/dev.yaml
  staging:
    values:
      - envs/staging.yaml
  prod:
    values:
      - envs/prod.yaml
```

This just **registers** 3 environments and which file belongs to each.

When you run `helmfile -e dev apply` — helmfile sees `-e dev` and knows to use `envs/dev.yaml`.
When you run `helmfile -e prod apply` — helmfile sees `-e prod` and knows to use `envs/prod.yaml`.

---

### Part 2 — `releases` block

Each release = one microservice deployment.

```yaml
- name: auth-service                         # what to call this release in kubernetes
  chart: ./charts/generic-service            # which helm chart to use (same for all 5)
  values:
    - services/auth-service.yaml             # service specific values
    - envs/{{ .Environment.Name }}.yaml      # ← this is the magic
```

`{{ .Environment.Name }}` — helmfile replaces this with whatever you passed in `-e`.

When you run `helmfile -e dev apply`:
```
{{ .Environment.Name }} = dev
envs/{{ .Environment.Name }}.yaml = envs/dev.yaml
```

When you run `helmfile -e prod apply`:
```
{{ .Environment.Name }} = prod
envs/{{ .Environment.Name }}.yaml = envs/prod.yaml
```

---

### Full Flow When You Run `helmfile -e dev apply`

```
helmfile -e dev apply
│
│  Step 1: reads environments block
│          sees dev → envs/dev.yaml
│
│  Step 2: loops through all 5 releases
│
│  For auth-service:
│  ├── chart = ./charts/generic-service
│  ├── values file 1 = services/auth-service.yaml
│  ├── values file 2 = envs/dev.yaml   ← dev replaced {{ .Environment.Name }}
│  └── runs internally:
│      helm install auth-service ./charts/generic-service \
│        -f services/auth-service.yaml \
│        -f envs/dev.yaml
│
│  For payment-service:
│  ├── chart = ./charts/generic-service
│  ├── values file 1 = services/payment-service.yaml
│  ├── values file 2 = envs/dev.yaml
│  └── runs internally:
│      helm install payment-service ./charts/generic-service \
│        -f services/payment-service.yaml \
│        -f envs/dev.yaml
│
│  For notification-service → same pattern
│  For user-service         → same pattern
│  For order-service        → same pattern
```

---

### What helmfile.yaml Replaces

Without helmfile you would manually run 5 commands:

```bash
helm install auth-service ./charts/generic-service \
  -f services/auth-service.yaml -f envs/dev.yaml

helm install payment-service ./charts/generic-service \
  -f services/payment-service.yaml -f envs/dev.yaml

helm install notification-service ./charts/generic-service \
  -f services/notification-service.yaml -f envs/dev.yaml

helm install user-service ./charts/generic-service \
  -f services/user-service.yaml -f envs/dev.yaml

helm install order-service ./charts/generic-service \
  -f services/order-service.yaml -f envs/dev.yaml
```

With helmfile — all 5 commands become one:

```bash
helmfile -e dev apply
```

**helmfile.yaml is just a list of all your helm commands in one file.** Instead of running 5 separate `helm install` commands manually, helmfile runs all of them for you with one command.
