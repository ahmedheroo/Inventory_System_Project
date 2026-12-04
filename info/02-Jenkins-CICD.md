# ⚙️ Complete Guide to Jenkins & CI/CD (Concepts + Project Code + Diagrams)

This guide builds on [`01-Docker.md`](01-Docker.md): once Docker packages our apps into images, **Jenkins** automates building, testing, tagging, pushing to Docker Hub, and deploying across environments.

Actual repository files covered here:
- [`Jenkinsfile`](../Jenkinsfile)
- [`infra/ansible/roles/jenkins/tasks/main.yml`](../infra/ansible/roles/jenkins/tasks/main.yml)
- [`docs/deployment.md`](../docs/deployment.md)

---

## 1. Core Concepts: CI vs. Continuous Delivery vs. Continuous Deployment

1. **Continuous Integration (CI):**
   Every code push triggers automated code checkout, NuGet restore, compilation (`dotnet build`), automated tests (`dotnet test`), and container builds (`docker compose build`).
   * **Goal:** Catch integration or build errors immediately (**Fail-Fast**) before bad code spreads.
2. **Continuous Delivery (CD — Implemented Here):**
   After CI passes, the pipeline pushes versioned Docker images to **Docker Hub** and deploys to staging/dev automatically, then pauses at a **Manual Approval Gate** (`Approve Prod`) before rolling out to production.
3. **Continuous Deployment:**
   Same as Continuous Delivery, except production releases happen automatically without human sign-off.

| Stage | Tools Used in This Project | Output |
| :--- | :--- | :--- |
| **CI** | Jenkins + `.NET 8 SDK Container` + `Docker Compose Build` | Compiled binaries, `.trx` test results, 6 local Docker images |
| **CD (Delivery)** | Jenkins + `Docker Hub` | 6 images pushed with `<build>-<sha>` and `:latest` tags |
| **CD (Deployment)** | Jenkins + `Ansible` + `k3s (Kubernetes)` | Live rollout on `dev-ec2` and (after approval) `prod-ec2` |

### End-to-End Pipeline Flow

```mermaid
flowchart LR
    Dev["Developer (git push)"] -->|"Webhook / Build Now"| J1["1. Checkout (Code + Tag Calculation)"]
    subgraph CI["CI Phase (Verify & Package)"]
        J1 --> J2["2. Restore & Build (.NET 8 SDK)"]
        J2 --> J3["3. Unit Tests (.trx artifacts)"]
        J3 --> J4["4. Docker Build (6 App Images)"]
    end
    subgraph CD["CD Phase (Deliver & Deploy)"]
        J4 -->|"on main or PUSH_IMAGES"| J5["5. Docker Push (tag + :latest)"]
        J5 -->|"when Ansible exists"| J6["6. Deploy Dev (dev-ec2 k3s)"]
        J6 --> J7{"7. Approve Prod (Manual Gate)"}
        J7 -->|"Approved"| J8["8. Deploy Prod (prod-ec2 via SSH)"]
    end
```

---

## 2. Pipeline as Code (`Pipeline script from SCM` vs. UI Script)

* **`Pipeline script` (Manual UI):** Script typed inside Jenkins UI text box. Hard to version-control, impossible to review via PR, and lost if Jenkins state is wiped.
* **`Pipeline script from SCM` (Pipeline as Code — Used Here):** Pipeline steps live in [`Jenkinsfile`](../Jenkinsfile) inside GitHub alongside the application code. Every change is tracked by Git history and automatically synced when Jenkins builds.

We use **Declarative Pipeline** syntax (`pipeline { agent any; options ...; stages { ... } }`), combined with targeted Groovy `script { }` blocks and a shared helper `runDotnet()` to eliminate duplicate code.

---

## 3. Jenkins Execution Architecture (Local Container vs. AWS EC2)

How does Jenkins run `.NET SDK` containers and build Docker images? Through **`/var/run/docker.sock`** (the host Docker Engine's UNIX socket).

```mermaid
flowchart TB
    subgraph Local["A) Local PC (Containerized Jenkins: jenkins-ci)"]
        JC["Container: jenkins-ci"] -->|"/var/run/docker.sock (Sibling Containers)"| HostDocker["Host Docker Engine (Docker Desktop)"]
        HostDocker -->|"--volumes-from jenkins-ci"| DotNet1["Container: mcr.microsoft.com/dotnet/sdk:8.0"]
    end

    subgraph AWS["B) AWS dev-ec2 (Installed via Ansible)"]
        JS["Systemd Service: jenkins (-Xmx512m)"] -->|"docker group access"| EC2Docker["Host Docker Engine (EC2)"]
        EC2Docker -->|"-v WORKSPACE:WORKSPACE"| DotNet2["Container: mcr.microsoft.com/dotnet/sdk:8.0"]
        JS -->|"ansible-playbook"| K3S["k3s Clusters (Dev & Prod)"]
    end
```

### ⚠️ Key Architectural Insight: Why `-v WORKSPACE` Fails Inside `jenkins-ci`
* When Jenkins runs **inside a Docker container** (`jenkins-ci`), its workspace lives inside a Docker volume at `/var/jenkins_home/workspace/...` — a path that does **not** exist on the Windows host filesystem.
* Passing `-v /var/jenkins_home/workspace/...` to the host Docker daemon mounts an empty directory into the `.NET` container, failing builds (`Project file does not exist`).
* **Our Solution (`runDotnet`):** Detects `/.dockerenv`. Inside a container, it passes **`--volumes-from`** so the `.NET` container shares Jenkins's exact volume; on bare-metal Ubuntu EC2, it uses **`-v ${WORKSPACE}:${WORKSPACE}`** directly.

---

## 4. Security & Credentials Management (`withCredentials`)

Sensitive secrets are never stored in Git or `Jenkinsfile`. They reside encrypted in the **Jenkins Credentials Store**:

| Credential ID | Kind | Purpose |
| :--- | :--- | :--- |
| **`dockerhub-credentials`** | Username with password | Required for `Docker Build` and `Docker Push` |
| **`ansible-vault-pass`** | Secret file | Decrypts `vault.yml` during AWS `Deploy Dev` & `Deploy Prod` |
| **`prod-ssh-key`** | SSH Username with private key | `ubuntu` user + `.pem` key to deploy from `dev-ec2` to `prod-ec2` |

### Why Use Single-Quoted `sh '''...'''` Inside `withCredentials`?
With double quotes (`sh """..."""`), Groovy interpolates secret strings directly into the script text before execution (triggering Jenkins security warnings). Single quotes (`sh '''...'''`) pass secrets strictly as shell environment variables (`$DOCKERHUB_PASSWORD`), which Jenkins automatically masks as `****` in console logs.

---

## 5. Line-by-Line Walkthrough of [`Jenkinsfile`](../Jenkinsfile)

### A) Options, Triggers, Parameters & Environment (Lines 22–55)

```groovy
pipeline {
    agent any

    options {
        timestamps()                                   // Prefix console lines with timestamps
        disableConcurrentBuilds()                      // Prevent overlapping builds from exhausting RAM
        buildDiscarder(logRotator(numToKeepStr: '20')) // Keep only the last 20 builds
    }

    triggers {
        githubPush() // Triggered automatically by GitHub webhook POST to <jenkins>/github-webhook/
    }

    parameters {
        booleanParam(
            name: 'PUSH_IMAGES',
            defaultValue: false,
            description: 'Push Docker images to Docker Hub even when building a non-main branch.'
        )
        choice(
            name: 'DEPLOY_TARGET',
            choices: ['auto', 'none', 'dev', 'dev-and-prod'],
            description: 'auto: deploy dev+prod on main only if Ansible is installed | none: CI + Docker Push only'
        )
    }
```
* **Jenkins Quirk Fixed Here:** `choice` parameters do **not** accept `defaultValue:` (unlike `booleanParam`); the first item in `choices` (`'auto'`) automatically acts as the default.

---

### B) Stage 1: `Checkout` & Environment Detection (Lines 61–76)

```groovy
        stage('Checkout') {
            steps {
                script {
                    def scmVars = checkout scm
                    env.GIT_SHORT_SHA = sh(script: 'git rev-parse --short HEAD', returnStdout: true).trim()
                    env.IMAGE_TAG     = "${env.BUILD_NUMBER}-${env.GIT_SHORT_SHA}"

                    // Works for both Multibranch Pipeline (BRANCH_NAME) and standard Pipeline (GIT_BRANCH)
                    def rawBranch = (env.BRANCH_NAME ?: scmVars?.GIT_BRANCH ?: env.GIT_BRANCH ?: '').trim()
                    env.IS_MAIN_BRANCH = (rawBranch == 'main' || rawBranch.endsWith('/main')).toString()
                    env.HAS_ANSIBLE    = (sh(script: 'command -v ansible-playbook >/dev/null 2>&1', returnStatus: true) == 0).toString()

                    echo "Branch=${rawBranch ?: 'unknown'} | isMain=${env.IS_MAIN_BRANCH} | hasAnsible=${env.HAS_ANSIBLE} | tag=${env.IMAGE_TAG}"
                }
            }
        }
```
* **`IMAGE_TAG = "${BUILD_NUMBER}-${GIT_SHORT_SHA}"`** (e.g., `12-568f215`): Uniquely ties every Docker image to both its Jenkins build number and exact Git commit for traceability and instant rollbacks.
* **Why manual `IS_MAIN_BRANCH` instead of `when { branch 'main' }`?** Built-in `when { branch 'main' }` reads `env.BRANCH_NAME`, which is **only** populated in **Multibranch Pipeline** jobs (`null` in regular Pipeline jobs!). Checking `scmVars?.GIT_BRANCH` fixes this so `Push` and `Deploy` work in standard Pipeline jobs too.
* **`HAS_ANSIBLE`:** Detects whether `ansible-playbook` is installed on the agent so local PC runs skip cloud deployment cleanly without failing.

---

### C) Stage 2: `Build & Test` + `runDotnet()` Helper (Lines 81–115, 298–323)

```groovy
        stage('Build & Test') {
            options { timeout(time: 30, unit: 'MINUTES') }
            stages {
                stage('Restore') { steps { script { runDotnet("restore \"${env.SOLUTION}\"") } } }
                stage('Build')   { steps { script { runDotnet("build \"${env.SOLUTION}\" --configuration Release --no-restore") } } }
                stage('Test') {
                    steps {
                        script {
                            runDotnet("test \"${env.SOLUTION}\" --configuration Release --no-build --logger \"trx;LogFilePrefix=results\" --results-directory TestResults")
                        }
                    }
                    post {
                        always {
                            archiveArtifacts allowEmptyArchive: true, artifacts: 'TestResults/**/*.trx'
                        }
                    }
                }
            }
        }
```

#### How `runDotnet()` Adapts Across Agents

```mermaid
flowchart TD
    Call["runDotnet(...) called"] --> Check{"Does /.dockerenv exist?"}
    Check -->|"Yes (Containerized Jenkins)"| Inspect{"docker inspect hostname OK?"}
    Inspect -->|"Yes"| VolID["VOL_ARG = --volumes-from $(hostname)"]
    Inspect -->|"No"| VolName["VOL_ARG = --volumes-from jenkins-ci"]
    Check -->|"No (EC2 Bare-Metal Host)"| VolHost["VOL_ARG = -v WORKSPACE:WORKSPACE"]
    VolID & VolName & VolHost --> Run["docker run --rm $VOL_ARG -u uid:gid mcr.microsoft.com/dotnet/sdk:8.0 dotnet ..."]
```

* **`--no-restore` & `--no-build`:** Avoid redundant work across sequential stages.
* **`-u "$(id -u):$(id -g)"`:** Runs the `.NET` container using the host `jenkins` UID/GID on Linux EC2 so generated `bin/`, `obj/`, and `.nuget/` files remain owned by `jenkins` and `deleteDir()` never hits `AccessDenied`.

---

### D) Stage 3 & Stage 4: `Docker Build` & `Docker Push` (Lines 120–184)

* **`Docker Build`:** Wraps `docker compose -f docker-compose.yml build --pull` inside `withCredentials` so `DOCKERHUB_USERNAME` and `IMAGE_TAG` are exported during image tagging (preventing `tag does not exist` errors later during push). `--pull` ensures fresh security patches on base images.
* **`Docker Push`:** Runs when `IS_MAIN_BRANCH == 'true'` **or** `params.PUSH_IMAGES == true`:
  1. Authenticates safely via `echo "$DOCKERHUB_PASSWORD" | docker login -u "$DOCKERHUB_USERNAME" --password-stdin`.
  2. Pushes **only** the 6 application services (`product-api identity-api inventory-api alert-api reporting-api console`), avoiding third-party images like `sqlserver` or `grafana`.
  3. Tags and pushes `:latest` alongside the immutable `<build>-<sha>` tag.
  4. `post { always }` runs `docker logout || true` and prunes dangling images/build caches older than `72h` (`docker image prune` / `docker builder prune`) to protect the 30 GB EC2 disk.

---

### E) Stages 5, 6, 7: Cloud Deployment (`Deploy Dev` → `Approve Prod` → `Deploy Prod`)

* **`Deploy Dev`:** Runs `ansible-playbook deploy.yml --limit dev --connection local` directly from `dev-ec2` (since Jenkins lives on `dev-ec2`).
* **`Approve Prod`:** Pauses for up to `1 DAYS` waiting for a human operator to click **`Deploy to prod`**.
* **`Deploy Prod`:** Connects from `dev-ec2` to `prod-ec2` over **Private IP** (`-e 'ansible_host={{ private_ip }}'`), matching the AWS Security Group rule allowing SSH only from `inventory-dev`'s security group over VPC private networking.

### F) Pipeline Cleanup (`post` — Lines 282–292)
* `deleteDir()` (built into Jenkins without requiring the external Workspace Cleanup plugin) clears the workspace after every build.

---

## 6. Automated GitHub Webhook Sequence

```mermaid
sequenceDiagram
    actor Dev as Developer
    participant GH as GitHub (main)
    participant JK as Jenkins (dev-ec2)
    participant DH as Docker Hub
    participant DevK8s as Dev k3s Cluster
    participant ProdK8s as Prod k3s Cluster

    Dev->>GH: git push origin main
    GH->>JK: HTTP POST /github-webhook/
    JK->>GH: Checkout code
    JK->>JK: Restore + Build + Test (.NET 8 SDK)
    JK->>JK: Docker Compose Build (6 Images)
    JK->>DH: Login + Push (tag & latest) + Logout
    JK->>DevK8s: ansible-playbook deploy.yml -l dev
    DevK8s-->>JK: Rollout Healthy (/sign-in = 200)
    JK-->>Dev: Wait at Approve Prod gate
    Dev->>JK: Click "Deploy to prod"
    JK->>ProdK8s: SSH (Private IP) -> deploy.yml -l prod
    ProdK8s-->>Dev: Production Updated!
```

---

## 7. Installing Jenkins on AWS (`infra/ansible/roles/jenkins`)

In [`infra/ansible/roles/jenkins/tasks/main.yml`](../infra/ansible/roles/jenkins/tasks/main.yml), Ansible automates server setup:
1. Installs **Java 21** (`openjdk-21-jre-headless`), **Jenkins LTS**, and **Ansible**.
2. Adds `jenkins` user to the **`docker`** group and restarts Jenkins (fixes `/var/run/docker.sock` permission denied).
3. Caps Jenkins JVM heap to **`-Xmx512m`** via systemd override (`/etc/systemd/system/jenkins.service.d/override.conf`) so it coexists cleanly with the dev k3s stack on a 4 GB RAM EC2 instance.

---

## 8. Top Jenkins CI/CD Discussion Q&A

1. **Q: If a developer pushes code with a syntax error or failing unit test, can it reach production?**
   - **A:** No. The pipeline follows **Fail-Fast**: if `Restore`, `Build`, or `Test` fails, Jenkins aborts immediately and never builds or pushes Docker images.

2. **Q: Why tag images with `<BUILD_NUMBER>-<GIT_SHORT_SHA>` instead of `:latest` alone?**
   - **A:** `:latest` is mutable and gives zero traceability or rollback capability. `<BUILD_NUMBER>-<GIT_SHORT_SHA>` permanently links every deployed image to an exact build and Git commit, enabling instant rollbacks by re-deploying an older tag.

3. **Q: Is your pipeline Continuous Delivery or Continuous Deployment?**
   - **A:** **Continuous Delivery**, because `dev` deploys automatically after tests pass, while `prod` requires explicit human authorization at the `Approve Prod` `input` stage.

4. **Q: How do you keep Docker Hub passwords and SSH keys safe in CI/CD?**
   - **A:** Secrets are stored encrypted in Jenkins Credentials Store, injected via `withCredentials` into single-quoted `sh '''` blocks (never Groovy-interpolated), masked automatically in logs, and cleared after push with `docker logout`.

5. **Q: How did you solve running `.NET` SDK builds when Jenkins itself runs inside a Docker container?**
   - **A:** Containerized Jenkins cannot host-bind-mount `-v /var/jenkins_home/workspace/...` from a Docker volume. `runDotnet()` detects `/.dockerenv` and switches to `--volumes-from` inside containers while keeping `-v` with `-u $(id -u):$(id -g)` on bare-metal EC2 hosts.

6. **Q: Why did you write custom `IS_MAIN_BRANCH` detection instead of `when { branch 'main' }`?**
   - **A:** `when { branch 'main' }` relies on `env.BRANCH_NAME`, which is only set by Multibranch Pipelines and is `null` in standard Pipeline jobs. Reading `scmVars.GIT_BRANCH` ensures branch gating works in both job types.
