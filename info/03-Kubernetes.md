# ☸️ Complete Guide to Kubernetes & Kustomize (Concepts + Project Code + Diagrams)

This guide builds on [`01-Docker.md`](01-Docker.md) and [`02-Jenkins-CICD.md`](02-Jenkins-CICD.md): after Docker packages our apps and Jenkins pushes versioned images to Docker Hub, **Kubernetes** schedules, heals, networks, and exposes the entire stack.

Actual repository files covered here:
- Base manifests: [`k8s/base/`](../k8s/base/)
- Environment overlays: [`k8s/overlays/`](../k8s/overlays/)
- `k3s` setup & pinned release templating: [`infra/ansible/roles/k3s/tasks/main.yml`](../infra/ansible/roles/k3s/tasks/main.yml) and [`release-kustomization.yaml.j2`](../infra/ansible/roles/deploy/templates/release-kustomization.yaml.j2)

---

## 1. Why Kubernetes When We Already Have Docker Compose?

Docker Compose is ideal for running containers on one machine during development. For cloud/production-style workloads, we need a **Container Orchestrator**:

| Capability | Docker Compose | Kubernetes (K8s) |
| :--- | :--- | :--- |
| **Self-Healing** | Simple restart policy on one host | Reconciles Desired State continuously; replaces crashed Pods |
| **Health Probes** | Single `healthcheck` | Separate `Startup`, `Readiness` (traffic gating), and `Liveness` (restart) probes |
| **Startup Dependencies** | `depends_on` (Compose only) | `initContainers` verify DB/broker TCP sockets before app startup |
| **Zero/Low-RAM Rollouts** | Stops old, starts new | Controlled `RollingUpdate` (`maxSurge` / `maxUnavailable`) |
| **Security & Routing** | Exposes ports directly on host | Internal-only `ClusterIP` services + single `Ingress` gateway |
| **Multi-Environment Config** | `.env` overrides | `ConfigMap` + `Secret` + `Kustomize` (`base` + `overlays`) |

---

## 2. Kubernetes Architecture: Control Plane vs. Worker Node

Every Kubernetes cluster consists of a **Control Plane** (the brain) and one or more **Worker Nodes** (the muscle running workloads).

```mermaid
flowchart TB
    Admin(["Engineer / Ansible (kubectl)"]) -->|"YAML / Kustomize"| API["kube-apiserver"]

    subgraph CP["Control Plane (Cluster Brain)"]
        API <--> ETCD[("etcd (Cluster State DB)")]
        SCH["kube-scheduler (Places Pods on Nodes)"] --> API
        CM["kube-controller-manager (Enforces replicas)"] --> API
    end

    subgraph WN["Worker Node (Runs Workloads)"]
        KL["kubelet (Node Agent)"]
        KP["kube-proxy (Service Networking)"]
        CR["containerd (Container Runtime)"]
        PODS["Pods: sqlserver-0, rabbitmq-0, 6 Apps, Grafana..."]
        KL --> CR --> PODS
    end

    API <-->|"Watch & Commands"| KL
    API -->|"Network Rules"| KP
```

### How It Runs in Our Project (Single-Node Cluster)
Both locally and on AWS, we run a **Single-Node Cluster** (Control Plane + Worker on the same machine to keep memory footprint within 4 GB):
1. **Locally:** Docker Desktop Kubernetes (`docker-desktop` node).
2. **On AWS EC2:** [`infra/ansible/roles/k3s/tasks/main.yml`](../infra/ansible/roles/k3s/tasks/main.yml) installs **k3s** (lightweight CNCF Kubernetes with built-in **Traefik Ingress** and **`local-path` storage**), configured with OOM safeguards:
   - `eviction-hard=memory.available<150Mi`
   - `system-reserved=memory=256Mi`

---

## 3. Full Cluster Map in This Project (11 Workloads + Ingress + PVCs)

```mermaid
flowchart TB
    Browser(["Browser / User"]) -->|"HTTP :80 (/)"| ING
    Browser -->|"HTTP :80 (/grafana)"| ING

    subgraph Cluster["Kubernetes Cluster — Namespace: inventory"]
        ING["Ingress: console (Nginx locally / Traefik on k3s)"]

        ING -->|"/"| S_CON["Service: console (ClusterIP :8080)"]
        ING -->|"/grafana"| S_GRAF["Service: grafana (ClusterIP :3000)"]

        S_CON --> P_CON["Deployment: console"]
        S_GRAF --> P_GRAF["Deployment: grafana"]

        P_CON -->|"REST HTTP"| S_ID["Service: identity-api :8080"]
        P_CON -->|"REST HTTP"| S_PROD["Service: product-api :8080"]
        P_CON -->|"REST HTTP"| S_INV["Service: inventory-api :8080"]
        P_CON -->|"REST HTTP"| S_ALR["Service: alert-api :8080"]
        P_CON -->|"REST HTTP"| S_REP["Service: reporting-api :8080"]

        S_ID --> P_ID["Deployment: identity-api"]
        S_PROD --> P_PROD["Deployment: product-api"]
        S_INV --> P_INV["Deployment: inventory-api"]
        S_ALR --> P_ALR["Deployment: alert-api"]
        S_REP --> P_REP["Deployment: reporting-api"]

        P_ID & P_PROD & P_INV & P_ALR & P_REP -->|"TDS :1433"| S_SQL["Service: sqlserver :1433"]
        P_INV & P_ALR & P_REP -->|"AMQP :5672"| S_RMQ["Service: rabbitmq :5672"]

        S_SQL --> P_SQL["StatefulSet: sqlserver-0"] --> PVC1[("PVC: 10Gi")]
        S_RMQ --> P_RMQ["StatefulSet: rabbitmq-0"] --> PVC2[("PVC: 2Gi")]

        P_GRAF -->|"PromQL"| S_PROM["Service: prometheus :9090"] --> P_PROM["Deployment: prometheus"]
        P_PROM -->|"Probe"| S_BB["Service: blackbox-exporter :9115"] --> P_BB["Deployment: blackbox-exporter"]
    end
```

---

## 4. Dissecting Every Kubernetes Object in Our Manifests

### A) `Namespace` — Isolation Boundary ([`namespace.yaml`](../k8s/base/namespace.yaml))
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: inventory
```
Isolates all project resources under the `inventory` namespace (`kubectl -n inventory ...`).

---

### B) `ConfigMap` — Non-Secret Configuration ([`config.yaml`](../k8s/base/config.yaml))
Separates shared environment settings from container images, loaded via `envFrom: configMapRef`:
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: inventory-config
data:
  ASPNETCORE_ENVIRONMENT: Development
  Database__Provider: SqlServer
  RabbitMq__HostName: rabbitmq
  RabbitMq__Port: "5672"
  RabbitMq__VirtualHost: /
  Services__ProductApi__BaseUrl: http://product-api:8080
  Services__InventoryApi__BaseUrl: http://inventory-api:8080
  Services__AlertApi__BaseUrl: http://alert-api:8080
  Services__ReportingApi__BaseUrl: http://reporting-api:8080
  Services__IdentityApi__BaseUrl: http://identity-api:8080
```
* Additionally, [`k8s/base/kustomization.yaml`](../k8s/base/kustomization.yaml#L28-L33) uses `configMapGenerator` to automatically convert [`inventory-overview.json`](../k8s/base/dashboards/inventory-overview.json) into a `grafana-dashboards` ConfigMap.

---

### C) `Secret` — Sensitive Data ([`secret.yaml`](../k8s/overlays/local/secret.yaml) & [`secret.yaml.j2`](../infra/ansible/roles/deploy/templates/secret.yaml.j2))
* **`local` overlay:** Includes development test secrets (`MSSQL_SA_PASSWORD`, `JWT_SIGNING_KEY`, etc.) using `stringData` (auto-encoded to Base64 by Kubernetes).
* **`dev` & `prod` on AWS:** No secrets live in Git! Ansible decrypts `vault.yml` and pipes `secret.yaml.j2` directly into `kubectl apply -f -` via `stdin` so plaintext secrets never touch disk.
* **Pod injection via `secretKeyRef`:**
  ```yaml
  env:
    - name: MSSQL_SA_PASSWORD
      valueFrom:
        secretKeyRef:
          name: inventory-secrets
          key: MSSQL_SA_PASSWORD
    - name: ConnectionStrings__InventoryDb
      value: "Server=sqlserver,1433;Database=InventoryDb;User Id=sa;Password=$(MSSQL_SA_PASSWORD);..."
  ```
  *(Note: `MSSQL_SA_PASSWORD` must be defined above `ConnectionStrings__InventoryDb` so Kubernetes interpolates `$(MSSQL_SA_PASSWORD)`.)*

####💡 Senior Pattern in [`release-kustomization.yaml.j2`](../infra/ansible/roles/deploy/templates/release-kustomization.yaml.j2#L12-L15): Secret Checksum Rollout
Normally, updating a Kubernetes `Secret` does **not** restart Pods reading it as environment variables. Ansible solves this by hashing the secrets into `commonAnnotations`:
```yaml
commonAnnotations:
  inventory-system/secrets-checksum: "{{ inventory_secrets | to_json | hash('sha256') }}"
```
Whenever a secret value changes, the annotation changes, triggering a clean rolling restart across all affected Pods!

---

### D) `Deployment` vs. `StatefulSet` + `PVC`

| Dimension | `Deployment` (6 Apps + Monitoring) | `StatefulSet` ([`sqlserver.yaml`](../k8s/base/sqlserver.yaml), [`rabbitmq.yaml`](../k8s/base/rabbitmq.yaml)) |
| :--- | :--- | :--- |
| **Workload Type** | Stateless (safe to recreate anytime) | Stateful (databases & message queues) |
| **Pod Identity** | Random hash suffix (`alert-api-54fd8ffc9d-rzbj5`) | Stable ordinal identity (`sqlserver-0`, `rabbitmq-0`) |
| **Storage** | Ephemeral (or `emptyDir`) | Persistent via `volumeClaimTemplates` (**PVC**: `10Gi` / `2Gi`) |

#### Important Details in `sqlserver.yaml` & `rabbitmq.yaml`:
* **`fsGroup: 10001`** on SQL Server: Grants the SQL container user write ownership on the mounted volume.
* **`MSSQL_MEMORY_LIMIT_MB: "2048"`**: Caps SQL Server's internal memory allocator so it respects container boundaries instead of sizing itself to the whole host node.
* **Omitted `storageClassName`:** Automatically picks up each cluster's default storage provider (`local-path` on k3s, `hostpath` on Docker Desktop, `gp2`/`gp3` on EKS).

---

### E) Inside a Microservice `Pod`: `RollingUpdate`, `InitContainers`, `Resources`, and the 3 Probes
Looking at [`inventory-api.yaml`](../k8s/base/inventory-api.yaml):

1. **Zero-Surge Rollout for 4 GB Nodes:**
   ```yaml
   strategy:
     type: RollingUpdate
     rollingUpdate:
       maxSurge: 0
       maxUnavailable: 1
   ```
   Stops the old Pod first (`maxUnavailable: 1`) and forbids running two copies simultaneously (`maxSurge: 0`) so memory doesn't spike during deployments.

2. **`initContainers` (`wait-for-sqlserver` & `wait-for-rabbitmq`):**
   ```yaml
   initContainers:
     - name: wait-for-sqlserver
       image: busybox:1.36
       command: ["sh", "-c", "until nc -z -w 2 sqlserver 1433; do echo waiting for sqlserver:1433; sleep 3; done"]
   ```
   Lightweight `busybox` init containers block app startup until TCP ports `1433` and `5672` respond, preventing boot-time crashes (this is why Pods briefly show `Init:0/2`).

3. **Resource Requests & Limits:**
   ```yaml
   resources:
     requests:
       cpu: 50m      # Reserved minimum for scheduler placement
       memory: 96Mi
     limits:
       memory: 256Mi # Hard ceiling before kernel OOMKill
   ```

4. **The 3 Health Probes Lifecycle:**

```mermaid
flowchart LR
    Init["InitContainers (nc -z sql/rmq)"] -->|"Success"| Start["Start Main Container"]
    Start --> SP["startupProbe (httpGet /health 5s × 36 = max 3m)"]
    SP -->|"First 200 OK"| RP["readinessProbe (httpGet /health every 10s)"]
    SP -->|"First 200 OK"| LP["livenessProbe (tcpSocket :8080 every 20s)"]
    RP -->|"200 OK"| Ready["1/1 Ready — Receives Service Traffic"]
    RP -->|"Fail"| NotReady["0/1 NotReady — Removed from Service (No Restart)"]
    LP -->|"3 Fails"| Kill["Kubelet Restarts Pod"]
```

* **Why does `livenessProbe` use `tcpSocket: 8080` instead of `httpGet /health`?**
  `/health` checks database connectivity and fails if SQL Server restarts or is down. If `livenessProbe` hit `/health`, Kubernetes would endlessly restart all 5 APIs during a DB blip even though restarting the APIs cannot fix SQL Server! Instead, `readinessProbe` pauses incoming traffic while `livenessProbe` only restarts dead/hung processes.

---

### F) `Service` vs. `Ingress` ([`ingress.yaml`](../k8s/base/ingress.yaml))

1. **`Service` (`ClusterIP`):** Gives dynamic Pods a stable internal DNS name (e.g., `inventory-api:8080`) using `selector: app: inventory-api`. All APIs, SQL Server, RabbitMQ, and Prometheus remain internal-only.
2. **`Ingress`:** The single external HTTP entrypoint on port `80`:
   ```yaml
   metadata:
     name: console
     annotations:
       # Prevents 60s idle drops on SignalR WebSockets (/hubs/live) & Grafana streams
       nginx.ingress.kubernetes.io/proxy-read-timeout: "3600"
       nginx.ingress.kubernetes.io/proxy-send-timeout: "3600"
   spec:
     ingressClassName: traefik   # Patched to nginx in overlays/local
     rules:
       - http:
           paths:
             - path: /grafana
               pathType: Prefix
               backend:
                 service: { name: grafana, port: { number: 3000 } }
             - path: /
               pathType: Prefix
               backend:
                 service: { name: console, port: { number: 8080 } }
   ```

---

## 5. How **Kustomize** Works (`base` + `overlays`)

```mermaid
flowchart TD
    Base["k8s/base/ (Shared 12 Manifests + Dashboard JSON)"]
    Base --> Local["overlays/local (Docker Desktop: nginx, local/*:1.0.0, secret.yaml)"]
    Base --> Dev["overlays/dev (AWS dev-ec2: traefik, Development)"]
    Base --> Prod["overlays/prod (AWS prod-ec2: traefik, Production)"]
    Dev & Prod --> Release["Ansible release-kustomization.yaml.j2 (Pinned image_tag + secrets-checksum)"]
```

Running `kubectl apply -k k8s/overlays/local` merges `base/` + environment patches (`ASPNETCORE_ENVIRONMENT`, `ingressClassName`, image tags) in memory and submits everything cleanly without duplicating YAML files.

---

## 6. Practical `kubectl` CLI & Troubleshooting Guide

### Essential Commands
```powershell
# Preview rendered YAML before applying
kubectl kustomize k8s/overlays/local

# Deploy or update the stack
kubectl apply -k k8s/overlays/local

# Inspect all resources in the inventory namespace
kubectl -n inventory get pods,svc,pvc,cm,secret,ingress

# Watch Pod boot transitions live (press Ctrl+C to exit!)
kubectl -n inventory get pods -w

# Inspect scheduling events, probes, and pull errors
kubectl -n inventory describe pod -l app=inventory-api

# Stream application logs (or initContainer logs with -c)
kubectl -n inventory logs -f deploy/inventory-api
kubectl -n inventory logs <pod-name> -c wait-for-sqlserver

# Direct local tunnel bypassing Ingress
kubectl -n inventory port-forward svc/console 5159:8080

# Trigger a manual rolling restart
kubectl -n inventory rollout restart deploy/console

# Monitor Pod CPU/RAM consumption
kubectl -n inventory top pods

# Delete the local deployment
kubectl delete -k k8s/overlays/local
```

### Troubleshooting Status Reference
| Pod Status | Meaning | Action |
| :--- | :--- | :--- |
| **`Init:0/2`** | Waiting for `sqlserver:1433` and `rabbitmq:5672` | Normal on cold boot; if stuck, check `sqlserver-0` logs |
| **`ImagePullBackOff`** | Image missing locally or Docker Hub repo is Private | Build local images (`docker compose build`) or make Docker Hub repos Public |
| **`CrashLoopBackOff`** | App crashed shortly after startup | Run `kubectl -n inventory logs <pod-name> --previous` |
| **`0/1 Running`** | Process running, `readinessProbe` not returning 200 yet | Check `describe pod` events or `/health` migrations |
| **`OOMKilled`** | Container exceeded `limits.memory` (e.g., `256Mi`) | Raise memory limit or investigate memory leak |

---

## 7. Top Kubernetes Discussion Q&A

1. **Q: Why use `StatefulSet` for SQL Server and RabbitMQ, and `Deployment` for the 6 apps?**
   - **A:** The APIs and Console are **stateless** — Pods are interchangeable and store no disk state. SQL Server and RabbitMQ are **stateful**, requiring stable network identities (`sqlserver-0`, `rabbitmq-0`) and dedicated persistent volumes (**PVCs**) via `volumeClaimTemplates` so data survives restarts.

2. **Q: Explain `startupProbe`, `readinessProbe`, and `livenessProbe`, and why `livenessProbe` checks TCP instead of `/health`.**
   - **A:** `startupProbe` allows slow initial boot/DB migrations without premature kills. `readinessProbe` checks `/health` to gate `Service` traffic. `livenessProbe` intentionally uses `tcpSocket: 8080` so a transient SQL Server outage stops traffic (`readiness`) without triggering pointless restart loops across all 5 APIs (`liveness`).

3. **Q: How do you prevent APIs from crashing before SQL Server and RabbitMQ are ready?**
   - **A:** Every service Pod defines `initContainers` (`busybox:1.36`) polling `nc -z sqlserver 1433` and `nc -z rabbitmq 5672`. Kubernetes holds the main container until all init containers succeed.

4. **Q: How did you fit 11 Pods cleanly onto a 4 GB RAM EC2 node?**
   - **A:** We used `maxSurge: 0, maxUnavailable: 1` rolling updates (preventing duplicate Pods during rollouts), explicit memory `requests`/`limits` on every container, `MSSQL_MEMORY_LIMIT_MB=2048` on SQL Server, plus 4 GB swap and `k3s` eviction thresholds.

5. **Q: Why use Kustomize (`base` + `overlays`)?**
   - **A:** To keep manifests DRY across `local`, `dev`, and `prod`. Shared topology lives once in `k8s/base/`, while each overlay only patches environment differences (`ASPNETCORE_ENVIRONMENT`, `ingressClassName`, and image tags).

6. **Q: How do Pods automatically pick up updated `Secret` values during deployments?**
   - **A:** Because Kubernetes does not restart Pods when a referenced `Secret` changes, Ansible injects a SHA-256 hash (`inventory-system/secrets-checksum`) into `commonAnnotations`, forcing a rolling update if and only if a secret changes.

7. **Q: Why are `proxy-read-timeout` and `proxy-send-timeout` set to `"3600"` on the Ingress?**
   - **A:** Default Ingress timeouts drop idle HTTP/WebSocket connections after 60 seconds. Raising them to 3600s keeps real-time **SignalR** (`/hubs/live`) and **Grafana** live connections stable.

8. **Q: Why aren't the 5 backend APIs exposed on the Ingress?**
   - **A:** Only the `console` calls the APIs internally over `ClusterIP` DNS. Keeping the APIs, databases, RabbitMQ, and Prometheus unexposed reduces external attack surface (**Defense in Depth**).
