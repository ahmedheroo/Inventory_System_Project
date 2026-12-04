# 🐳 Complete Guide to Docker & Docker Compose (Concepts + Project Code + Diagrams)

This guide explains **Docker concepts from scratch** and connects every concept directly to the actual code in the **Inventory System** repository:
- [`.dockerignore`](../.dockerignore)
- [`Dockerfile`](../Dockerfile)
- [`docker-compose.yml`](../docker-compose.yml)
- [`.env.example`](../.env.example)

---

## 1. The Problem Docker Solves (Why Use Containers?)

Traditionally, an application written on one machine (.NET 8.0.10 on Windows with SQL Server 2022) often fails on a teammate's PC or on a Linux cloud server because of missing runtimes, different OS libraries, or conflicting ports — the classic **"It works on my machine!"** problem.

**Before Docker (Virtual Machines — VMs):**
Each app ran inside a full VM containing a **complete Guest OS**, eating gigabytes of RAM/disk and taking minutes to boot.

**With Docker (Containers):**
Containers **share the host OS kernel**, while isolating each app's processes, filesystem, environment variables, and libraries inside lightweight sandboxes (**Process Isolation**).

### Visual Comparison: Virtual Machine vs. Docker Container

```mermaid
flowchart LR
    subgraph VM["Virtual Machine (Heavyweight)"]
        direction TB
        V_App["App A + Libs"] --> V_OS["Full Guest OS (GBs)"]
        V_OS --> Hypervisor["Hypervisor"]
        Hypervisor --> V_HostOS["Host OS + Hardware"]
    end

    subgraph Docker["Docker Containers (Lightweight)"]
        direction TB
        C_App1["Product API (.NET 8)"] --> Engine["Docker Engine"]
        C_App2["Inventory API (.NET 8)"] --> Engine
        C_App3["SQL Server 2022"] --> Engine
        Engine --> HostKernel["Shared Host OS Kernel + Hardware"]
    end
```

| Feature | Virtual Machine (VM) | Docker Container |
| :--- | :--- | :--- |
| **Size** | Gigabytes (includes full Guest OS) | Megabytes (app + dependencies only) |
| **Boot Time** | Minutes | Seconds |
| **Memory Overhead** | High (static RAM per OS) | Minimal (shared kernel, dynamic usage) |
| **Portability** | Heavy to move across hosts | Runs identically on Windows / Linux / AWS |

---

## 2. The 6 Core Docker Concepts

1. **`Dockerfile` (The Recipe):** A text file containing step-by-step build instructions (`FROM`, `COPY`, `RUN`, `ENTRYPOINT`).
2. **`Docker Image` (Read-Only Template):** The compiled artifact produced by `docker build`. Built from cached, read-only **layers**.
3. **`Docker Container` (Running Instance):** A live execution of an Image. Docker adds one thin **Writable Layer** on top of the read-only Image layers.
4. **`Docker Registry / Docker Hub` (Image Storage):** Like GitHub for container images. Push built images (`docker push`) so any server can download them (`docker pull`).
5. **`Docker Volume` (Persistent Storage):** A container's writable layer disappears when the container is deleted. Volumes map paths to persistent host storage so database/broker files survive restarts.
6. **`Docker Network` (Internal Networking & DNS):** An isolated virtual network connecting containers so they talk using service names (`sqlserver`, `rabbitmq`) instead of volatile IP addresses.

### Image & Container Lifecycle Workflow

```mermaid
flowchart LR
    DF["Dockerfile (Build Recipe)"] -->|"docker build"| IMG["Docker Image (Read-Only Layers)"]
    IMG -->|"docker run / compose up"| CNT["Docker Container (Running App)"]
    IMG -->|"docker push"| HUB["Docker Hub Registry (Cloud)"]
    HUB -->|"docker pull"| SRV["Teammate PC / AWS EC2"]
    SRV -->|"docker run"| CNT2["Identical Running Container"]
```

---

## 3. Dissecting `.dockerignore` (Controlling the Build Context)

Before Docker runs the first line of `Dockerfile`, the CLI sends the workspace directory (**Build Context**) to the **Docker Daemon**. [`.dockerignore`](../.dockerignore) excludes unnecessary, unsafe, or OS-incompatible files:

```gitignore
# 1. Critical: exclude host-built Windows artifacts
**/bin/
**/obj/

# 2. IDE tooling and Git history
.vs/
.git/
.gitignore
.github/
.freebuff/

# 3. Documentation (not required at runtime)
docs/
*.docx
*.md

# 4. Local SQLite fallback DB files and runtime leftovers
**/*.db
**/*.db-shm
**/*.db-wal
artifacts/

# 5. Secrets and compose definitions (never bake .env into an image!)
.env
*.env
docker-compose*.yml
Dockerfile
.dockerignore
```

### Why This Matters in a Discussion
1. **Preventing Windows/Linux conflicts (`**/bin/`, `**/obj/`):** Copying Windows-generated `obj/project.assets.json` or Debug binaries into a Linux container breaks restores or leaks wrong binaries.
2. **Security (`*.env`):** Prevents accidentally baking local passwords/secrets into an image pushed to Docker Hub.
3. **Build speed:** Skipping `.git/`, `.vs/`, and `*.docx` keeps the build context tiny and fast.

---

## 4. Dissecting `Dockerfile` (Multi-Stage + Shared Template)

Our solution has **6 .NET applications** (5 APIs + 1 Web Console). Instead of maintaining 6 separate Dockerfiles, we use **one parameterized Multi-Stage `Dockerfile`** driven by `ARG PROJECT`.

### Multi-Stage Build Flow

```mermaid
flowchart TD
    subgraph Stage1["Stage 1: Build (Temporary — Contains Full .NET SDK)"]
        S1["FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build"] --> S2["WORKDIR /src"]
        S2 --> S3["COPY . ."]
        S3 --> S4["RUN dotnet restore InventorySystem.sln (Layer Cached)"]
        S4 --> S5["ARG PROJECT (Selects target .csproj)"]
        S5 --> S6["RUN dotnet publish $PROJECT --no-restore -o /app"]
        S6 --> S7["Write assembly name to /app/.entry-assembly"]
    end

    subgraph Stage2["Stage 2: Runtime (Final Image — Small & Hardened)"]
        R1["FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS runtime"] --> R2["Install curl for HEALTHCHECK"]
        R2 --> R3["COPY --from=build /app . (Published binaries only)"]
        R3 --> R4["USER $APP_UID (Non-root execution)"]
        R4 --> R5["EXPOSE 8080 + ASPNETCORE_HTTP_PORTS=8080"]
        R5 --> R6["HEALTHCHECK: curl /health every 10s"]
        R6 --> R7["ENTRYPOINT: exec dotnet /app/<assembly>.dll"]
    end

    S7 -->|"Discard SDK & source code; keep /app only"| R3
```

### Line-by-Line Walkthrough of [`Dockerfile`](../Dockerfile)

```dockerfile
# ==============================================================================
# Stage 1: Build — Uses the heavy SDK image to compile .NET 8 projects
# ==============================================================================
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build

WORKDIR /src

# Copy repository files (excluding patterns in .dockerignore)
COPY . .

# Restore NuGet dependencies for the entire solution BEFORE choosing a project.
# Benefit: Docker caches this layer, so all 6 services reuse the same restore cache!
RUN dotnet restore InventorySystem.sln

# Build-time argument passed by docker-compose.yml specifying which .csproj to publish
ARG PROJECT
# Fail immediately if someone forgets --build-arg PROJECT=...
RUN test -n "$PROJECT" 

# Publish only the requested service in Release mode without re-restoring,
# and save the DLL base name into /app/.entry-assembly for generic startup
RUN dotnet publish "$PROJECT" \
        --configuration Release \
        --output /app \
        --no-restore \
    && basename "$PROJECT" .csproj > /app/.entry-assembly

# ==============================================================================
# Stage 2: Runtime — Lightweight ASP.NET Core runtime image (No SDK, no source)
# ==============================================================================
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS runtime

# Install curl for container HEALTHCHECK and clean apt lists to minimize size
RUN apt-get update \
    && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

# Copy ONLY the compiled output from Stage 1; SDK & source files are left behind
COPY --from=build /app .

# Security: run as non-root user provided by .NET 8 base images
USER $APP_UID

# Configure ASP.NET Core to listen on port 8080 inside the container
ENV ASPNETCORE_HTTP_PORTS=8080 \
    DOTNET_RUNNING_IN_CONTAINER=true

# Document container listening port
EXPOSE 8080

# Built-in Docker health check probing /health
HEALTHCHECK --interval=10s --timeout=5s --start-period=30s --retries=10 \
    CMD curl -fsS http://localhost:8080/health -o /dev/null || exit 1

# Generic entrypoint using `exec` so dotnet replaces /bin/sh as PID 1
ENTRYPOINT ["/bin/sh", "-c", "exec dotnet /app/$(cat /app/.entry-assembly).dll"]
```

### Key Engineering Details
1. **Why `exec dotnet ...` instead of `dotnet ...`?**
   `exec` replaces `/bin/sh` with `dotnet` as **PID 1**. When `docker stop` sends `SIGTERM`, the .NET process receives it directly and shuts down cleanly (**Graceful Shutdown**) rather than being killed abruptly after a timeout.
2. **Why place `ARG PROJECT` *after* `RUN dotnet restore`?**
   In Docker, once an `ARG` value changes, all layers *below* it invalidate cache. Putting `dotnet restore InventorySystem.sln` *above* `ARG PROJECT` lets all 6 microservice builds share one cached restore layer!

---

## 5. Dissecting Docker Compose ([`docker-compose.yml`](../docker-compose.yml))

`Dockerfile` builds one container; our platform runs **11 interconnected containers** with startup ordering, environment variables, health checks, and persistent volumes. `docker-compose.yml` orchestrates all 11 locally.

### Full 11-Container Architecture & Data Flow

```mermaid
flowchart TB
    User(["Browser / User"]) -->|":5159"| Console["inventory-console (Web UI)"]
    User -->|":3000"| Grafana["inventory-grafana"]
    User -->|":9091"| Prom["inventory-prometheus"]
    User -->|":15672"| RMQ["inventory-rabbitmq"]

    Console -->|"HTTP :8080"| Identity["inventory-identity-api (:5402)"]
    Console -->|"HTTP :8080"| Product["inventory-product-api (:5251)"]
    Console -->|"HTTP :8080"| Inventory["inventory-inventory-api (:5102)"]
    Console -->|"HTTP :8080"| Alert["inventory-alert-api (:5212)"]
    Console -->|"HTTP :8080"| Reporting["inventory-reporting-api (:5312)"]

    Inventory -->|"REST check"| Product
    Reporting -->|"REST enrich"| Product

    Inventory -->|"AMQP :5672 (Events)"| RMQ
    RMQ -->|"Consume events"| Alert
    RMQ -->|"Consume events"| Reporting

    Product & Identity & Inventory & Alert & Reporting -->|"TDS :1433"| SQL["inventory-sqlserver (:1433)"]

    Prom -->|"Scrape /probe"| Blackbox["inventory-blackbox-exporter (:9115)"]
    Prom -->|"Metrics :15692"| RMQ
    Blackbox -->|"HTTP /health & TCP"| Console & Product & Identity & Inventory & Alert & Reporting & SQL & RMQ
    Grafana -->|"PromQL :9090"| Prom

    SQL -.->|"Volume"| V_SQL[("sqlserver-data")]
    RMQ -.->|"Volume"| V_RMQ[("rabbitmq-data")]
    Prom -.->|"Volume"| V_Prom[("prometheus-data")]
    Grafana -.->|"Volume"| V_Graf[("grafana-data")]
```

### Deep Dive into `docker-compose.yml` Sections

#### A) Stateful Infrastructure (`sqlserver` & `rabbitmq`)
```yaml
services:
  sqlserver:
    image: mcr.microsoft.com/mssql/server:2022-latest
    container_name: inventory-sqlserver
    environment:
      ACCEPT_EULA: "Y"
      # ${VAR:-DEFAULT} reads from .env/shell or falls back to DEFAULT
      MSSQL_SA_PASSWORD: "${MSSQL_SA_PASSWORD:-InventoryDB@123}"
      MSSQL_PID: "Developer"
    ports:
      - "1433:1433"
    volumes:
      - sqlserver-data:/var/opt/mssql
    healthcheck:
      test: ["CMD-SHELL", "/opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -P \"$$MSSQL_SA_PASSWORD\" -C -Q 'SELECT 1' || exit 1"]
      interval: 10s
      timeout: 5s
      retries: 15
      start_period: 30s
    restart: unless-stopped
```
* **Why `$$MSSQL_SA_PASSWORD` (double `$`)?** Single `$` is interpolated by Docker Compose on the host before starting the container; `$$` escapes it so the shell *inside* the container evaluates `$MSSQL_SA_PASSWORD` at healthcheck runtime.
* **`restart: unless-stopped`:** Containers automatically restart after crashes or Docker Desktop reboots unless explicitly stopped with `docker compose stop/down`.

#### B) The 6 .NET Microservices (Example: [`product-api`](../docker-compose.yml#L47-L64))
```yaml
  product-api:
    build:
      context: .
      args:
        PROJECT: src/Services/Product/Product.Api/Product.Api.csproj
    image: ${DOCKERHUB_USERNAME}/inventory-product-api:${IMAGE_TAG:-1.0.0}
    container_name: inventory-product-api
    environment:
      ASPNETCORE_ENVIRONMENT: "${ASPNETCORE_ENVIRONMENT:-Development}"
      Database__Provider: SqlServer
      ConnectionStrings__ProductDb: "Server=sqlserver,1433;Database=ProductDb;User Id=sa;Password=${MSSQL_SA_PASSWORD:-InventoryDB@123};TrustServerCertificate=True;MultipleActiveResultSets=True"
    ports:
      - "5251:8080"   # Host Port 5251 -> Container Port 8080
    depends_on:
      sqlserver:
        condition: service_healthy
    restart: unless-stopped
```

**4 Crucial Compose Concepts Here:**
1. **`build:` + `image:` together:** `docker compose build` compiles the app and tags the resulting image as `${DOCKERHUB_USERNAME}/inventory-product-api:${IMAGE_TAG}`; `docker compose push` pushes that exact tag to Docker Hub; `docker compose pull` downloads pre-built images without needing the source code.
2. **Port Mapping (`host:container`):** Inside each isolated container, ASP.NET Core listens on `8080`. On your Windows host, each service maps a distinct external port (`5251`, `5402`, `5102`, `5212`, `5312`, `5159`) so they don't collide.
3. **Internal Docker DNS:** Containers talk via service keys (`Server=sqlserver,1433`, `http://product-api:8080`) resolved by Docker's embedded DNS — never `localhost` (which inside a container refers only to that container itself).
4. **`.NET` Double Underscore (`__`):** In Linux environment variables, `__` maps to nested JSON configuration keys (`ConnectionStrings__ProductDb` → `ConnectionStrings:ProductDb`).

#### C) Smart Startup Ordering (`depends_on` Conditions)

```mermaid
flowchart LR
    SQL["sqlserver (healthy)"] --> Product["product-api (started)"]
    SQL --> Identity["identity-api (healthy)"]
    SQL & RMQ["rabbitmq (healthy)"] --> Alert["alert-api"]
    SQL & RMQ & Product --> Inventory["inventory-api"]
    SQL & RMQ & Product --> Reporting["reporting-api"]
    Identity & Product & Inventory & Alert & Reporting --> Console["console (:5159)"]
```

* **`condition: service_healthy`:** Waits until the dependency passes its `healthcheck` (e.g., `inventory-api` waits for `sqlserver` and `rabbitmq` to actually accept queries/connections).
* **`condition: service_started`:** Starts immediately after the container starts (e.g., `console` only needs `identity-api` to be *healthy* for sign-in, while showing graceful unavailable states if another API is still warming up).
* **Custom Healthcheck on `console`:** Because `console` is an MVC web UI without `/health`, its Compose healthcheck probes `/sign-in`.

#### D) Storage Strategy: Named Volumes vs. Bind Mounts
* **Named Volumes** (`sqlserver-data`, `rabbitmq-data`, `prometheus-data`, `grafana-data`): Managed by Docker to persist state across `docker compose down` / `up`.
* **Read-Only Bind Mounts (`:ro`)** (used by `blackbox-exporter`, `prometheus`, `grafana`): Maps local config files (`./monitoring/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml:ro`) directly into the container so config tweaks take effect without rebuilding images.

---

## 6. Environment Configuration ([`.env.example`](../.env.example))

Copy `.env.example` to `.env` before running Compose locally:
* `DOCKERHUB_USERNAME=local` and `IMAGE_TAG=1.0.0` (matches `k8s/overlays/local` image names!)
* `ASPNETCORE_ENVIRONMENT=Development` (enables Swagger and sample seed data)
* Database, RabbitMQ, Grafana credentials, and `JWT_SIGNING_KEY` (must be >= 32 characters).

---

## 7. Essential Docker & Compose CLI Cheat Sheet

```powershell
# 1. Create your local .env file
Copy-Item .env.example .env

# 2. Build all 6 application images without starting containers
docker compose build

# 3. Build and start all 11 containers in background (-d = Detached)
docker compose up -d --build

# 4. Pull pre-built images from Docker Hub and start without building
docker compose pull
docker compose up -d

# 5. Check container status and health checks
docker compose ps

# 6. Stream live logs for a specific service
docker compose logs -f inventory-api

# 7. Open an interactive shell inside a running container
docker exec -it inventory-inventory-api /bin/sh

# 8. Stop and remove containers (KEEPS database & RabbitMQ data volumes)
docker compose down

# 9. ⚠️ Stop, remove containers AND wipe all persistent Volumes
docker compose down -v
```

---

## 8. Top Docker Discussion Q&A

1. **Q: Why did you use a Multi-Stage Build in `Dockerfile`?**
   - **A:** To separate the heavy compilation SDK (`mcr.microsoft.com/dotnet/sdk:8.0`) from the runtime environment (`aspnet:8.0`). This shrinks image size, prevents source code and SDK tools from reaching production, and runs the app as a non-root user (`USER $APP_UID`).

2. **Q: Why is there only one `Dockerfile` for 6 different .NET apps?**
   - **A:** To eliminate duplication (DRY). `docker-compose.yml` passes `ARG PROJECT` per service, and running `dotnet restore InventorySystem.sln` before `ARG PROJECT` lets all 6 builds share a single cached NuGet restore layer.

3. **Q: What is the difference between `COPY` and a `Volume`?**
   - **A:** `COPY` bakes files permanently into read-only Image layers at build time. A `Volume` mounts external storage at runtime so database state survives container replacement (`sqlserver-data`) or local config files can be injected read-only (`:ro`).

4. **Q: How do containers communicate if their internal IP addresses change?**
   - **A:** Docker Compose creates an isolated bridge network with an embedded DNS server. Containers resolve each other by service name (`Server=sqlserver,1433`, `http://product-api:8080`) rather than `localhost` or hardcoded IPs.

5. **Q: What is the difference between `EXPOSE` in `Dockerfile` and `ports` in `docker-compose.yml`?**
   - **A:** `EXPOSE 8080` is documentation metadata for internal container networking. `ports: "5251:8080"` publishes and forwards host port `5251` into container port `8080` so browsers/clients outside Docker can reach it.

6. **Q: Why doesn't `docker compose down` delete database records?**
   - **A:** SQL Server writes to a persistent Named Volume (`sqlserver-data`) independent of container lifecycle. Data is only wiped if you explicitly run `docker compose down -v`.
