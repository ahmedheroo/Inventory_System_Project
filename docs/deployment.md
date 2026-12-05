# Deployment

The pipeline deploys the **dev** environment with **Docker Compose** on the same EC2 instance that runs
Jenkins. The Kubernetes (k3s) + Ansible + Vault setup further down is kept in the repository but is
**not used by the Jenkinsfile** at the moment.

```
GitHub push (main) ──webhook──▶ Jenkins (dev EC2)
                                 ├─ dotnet restore / build / test     (SDK on the host)
                                 ├─ docker compose build / push  ──▶ Docker Hub  <user>/inventory-*:<build>-<sha> (+ latest)
                                 ├─ Deploy Dev: docker compose up -d in /opt/inventory  (same server)
                                 └─ Smoke Test: curl every /health and the console's /sign-in
```

Other branches stop after *Docker Build* (nothing is pushed or deployed).

## Dev deploy with Docker Compose

### One-time setup

1. **Server** (SSH in as `ubuntu`). Stop any stack you started by hand from another folder first
   (`docker compose down` there, *without* `-v`, so the database volumes stay), then:

   ```bash
   sudo mkdir -p /opt/inventory
   sudo chown jenkins: /opt/inventory
   ```

   The pipeline always uses the compose project name `inventory`, so the volumes
   (`inventory_sqlserver-data`, …) and containers are the same ones a manual
   `docker compose up` in a folder named `inventory` would create.

2. **Jenkins credential** — *Manage Jenkins → Credentials → (global) → Add*:
   - Kind **Secret file**, ID **`inventory-dev-env`**
   - File: a copy of [`.env.example`](../.env.example) with `DOCKERHUB_USERNAME` set to your Docker Hub
     user and your own passwords. `IMAGE_TAG` in it is ignored (the pipeline writes the tag it just
     built).
   - `MSSQL_SA_PASSWORD` and `RABBITMQ_*` are stored in the volumes the first time they are created;
     changing them later needs `docker compose down -v` (which deletes the data).

3. **Security group** `inventory-dev`: open 5159 (console) and, if you want them, 3000 (Grafana) and
   15672 (RabbitMQ UI) to *My IP* only. Never open 1433 or 5672.

4. **Memory.** Jenkins, a `dotnet build` and 11 containers share the instance. On a t3.medium (4 GB)
   add swap or resize to **t3.large** if builds or SQL Server get OOM-killed.

### What every push to `main` does

- **Deploy Dev** copies `docker-compose.yml`, `monitoring/` and the `.env` (with
  `IMAGE_TAG=<build>-<sha>` appended) into `/opt/inventory`, then runs
  `docker compose up -d --no-build --remove-orphans`. Compose recreates only the containers whose
  image changed; SQL Server and RabbitMQ keep running and keep their data.
- **Smoke Test** waits up to ~2.5 minutes per app for `http://localhost:<port>/health` (5251, 5402, 5102,
  5212, 5312) and `http://localhost:5159/sign-in`. If one never answers, the build fails and the log
  shows `docker compose ps` and that container's last 50 log lines.

Open `http://<dev-elastic-ip>:5159` and sign in as `manager`, `clerk` or `viewer`
(password `inventory-console-2026` in Development).

### Day-to-day on the server

The files in `/opt/inventory` belong to the `jenkins` user and the `.env` is readable only by it, so run
compose as that user:

```bash
cd /opt/inventory
sudo -u jenkins docker compose ps                       # what runs, and its health
sudo -u jenkins docker compose logs -f inventory-api    # follow one service
sudo -u jenkins docker compose restart console
free -h; docker stats --no-stream                       # memory
```

**Rollback** = run an older tag. Every build's tag is in its Jenkins log (`Image tag: 14-28a9019`):

```bash
cd /opt/inventory
sudo -u jenkins sed -i 's/^IMAGE_TAG=.*/IMAGE_TAG=14-28a9019/' .env
sudo -u jenkins docker compose up -d --no-build   # run `... docker compose pull` first if that image is gone
```

The next push to `main` deploys the new build again.

## Prod (not automated yet)

The plan for prod is the same compose stack on a second EC2 instance: an `input` approval stage in the
Jenkinsfile, then a stage that copies the same files and a prod `.env` (Secret file credential,
`ASPNETCORE_ENVIRONMENT=Production`, a real `JWT_SIGNING_KEY`) over SSH and runs
`docker compose pull && docker compose up -d --no-build` there. Until then, prod can be run by hand
the same way as dev.

---

# Parked: AWS EC2 + Ansible + k3s

> Everything below is the earlier Kubernetes design. The files (`k8s/`, `infra/ansible/`) still work,
> but the Jenkinsfile no longer calls Ansible, so the `ansible-vault-pass` and `prod-ssh-key`
> credentials are not needed. Use it by hand (section 4) if you want to try k3s.

Two environments, each a single EC2 instance running its own one-node Kubernetes cluster (k3s):

| | dev EC2 | prod EC2 |
| --- | --- | --- |
| Runs | k3s + the dev stack, **and Jenkins** | k3s + the prod stack |
| `ASPNETCORE_ENVIRONMENT` | Development (sample catalogue, Swagger) | Production |
| Deployed | `deploy.yml -l dev` (by hand) | `deploy.yml -l prod` (by hand) |
| URL | `http://<dev-elastic-ip>/` | `http://<prod-elastic-ip>/` |


| Path | What it is |
| --- | --- |
| [`k8s/base`](../k8s/base) | Kubernetes manifests: SQL Server + RabbitMQ StatefulSets, the six apps, Traefik ingress for the console |
| [`k8s/overlays/{dev,prod}`](../k8s/overlays) | Per-environment settings (Kustomize) |
| [`infra/ansible`](../infra/ansible) | `site.yml` configures the servers, `deploy.yml` deploys a release |
| [`Jenkinsfile`](../Jenkinsfile) | The pipeline |

> **Memory.** A t3.medium has 4 GB. SQL Server is capped at 2 GB (`MSSQL_MEMORY_LIMIT_MB`), each app at
> 256 MiB, Jenkins at 512 MB of heap, and Ansible adds 4 GB of swap. Dev is the tight one (Jenkins and a
> `dotnet build` run next to the stack). If builds get OOM-killed, resize only the dev instance to
> t3.large (stop → *Change instance type* → start; the Elastic IP stays).

## 1. Create the EC2 instances (AWS console, once)

1. **Key pair**: EC2 → Key pairs → *Create* (`inventory-key`, `.pem`). Keep the file; Ansible and Jenkins use it.
2. **Security groups** (EC2 → Security groups), in the default VPC:
   - `inventory-dev`
     - SSH 22 from *My IP*
     - TCP 8080 (Jenkins) from *My IP*, and from GitHub's hook addresses
       (`https://api.github.com/meta`, the `hooks` list: currently `192.30.252.0/22`, `185.199.108.0/22`,
       `140.82.112.0/20`, `143.55.64.0/20`)
     - HTTP 80 from `0.0.0.0/0`
   - `inventory-prod`
     - SSH 22 from *My IP*, and from the security group `inventory-dev` (so Jenkins can deploy)
     - HTTP 80 from `0.0.0.0/0`
   - Never open 6443 (Kubernetes API), 1433, 5672 or 15672.
3. **Instances** (EC2 → Launch instance), twice:
   - Name `inventory-dev` / `inventory-prod`
   - AMI **Ubuntu Server 24.04 LTS** (x86_64), type **t3.medium**
   - Key pair `inventory-key`, security group `inventory-dev` / `inventory-prod`
   - Storage **30 GiB gp3**
4. **Elastic IPs**: EC2 → Elastic IPs → *Allocate*, twice, then *Associate* one with each instance, so the
   addresses survive a stop/start.
5. Write the addresses into [`infra/ansible/inventory/hosts.ini`](../infra/ansible/inventory/hosts.ini):
   both Elastic IPs, and the prod instance's **private** IPv4 (instance details) as `private_ip`.

## 2. Ansible on your PC (WSL)

Ansible does not run on Windows itself; use the Ubuntu WSL distribution:

```bash
sudo apt update && sudo apt install -y ansible
```

Copy the key somewhere with Linux permissions (SSH refuses a key on `/mnt/c` that is readable by others):

```bash
mkdir -p ~/.ssh && cp /mnt/c/Users/<you>/Downloads/inventory-key.pem ~/.ssh/ && chmod 600 ~/.ssh/inventory-key.pem
```

Run everything below from `infra/ansible` (inside WSL: `cd /mnt/e/WORK/InventorySystem/infra/ansible`).
Ansible ignores an `ansible.cfg` in a world-writable folder, which `/mnt/e` is under WSL's default
mount options. Either export it explicitly:

```bash
export ANSIBLE_CONFIG=$PWD/ansible.cfg
```

or clone the repository inside the WSL home directory and work there.

### 2.1 Secrets (ansible-vault)

For each environment, copy the example, fill in real values, and encrypt it:

```bash
cp group_vars/dev/vault.example.yml  group_vars/dev/vault.yml
cp group_vars/prod/vault.example.yml group_vars/prod/vault.yml
# edit both (different values for prod!), then:
ansible-vault encrypt group_vars/dev/vault.yml group_vars/prod/vault.yml
```

Use **one** vault password for both files; it becomes the Jenkins credential `ansible-vault-pass`.
The encrypted `vault.yml` files are committed (Jenkins reads them from the checkout); never commit them
unencrypted. Edit later with `ansible-vault edit group_vars/prod/vault.yml`.

Set your Docker Hub user in [`group_vars/all/main.yml`](../infra/ansible/group_vars/all/main.yml)
(`dockerhub_username`). The image repositories must be **public**, or the cluster can't pull them.

### 2.2 Configure both servers

```bash
ansible all -m ping --private-key ~/.ssh/inventory-key.pem
ansible-playbook site.yml --private-key ~/.ssh/inventory-key.pem
```

This updates the OS, adds swap, installs k3s on both, and Docker + Jenkins (+ Ansible) on dev. The last
task prints Jenkins' URL and initial admin password. Check:

```bash
ssh -i ~/.ssh/inventory-key.pem ubuntu@<dev-ip> 'kubectl get nodes; sudo -u jenkins docker info --format "{{.ServerVersion}}"'
ssh -i ~/.ssh/inventory-key.pem ubuntu@<prod-ip> 'kubectl get nodes'
```

`site.yml` is safe to run again at any time.

## 3. Jenkins (once)

1. Open `http://<dev-elastic-ip>:8080`, paste the initial admin password, install the suggested plugins,
   create your admin user.
2. *Manage Jenkins → Plugins*, install: **Docker Pipeline**, **GitHub**, **Workspace Cleanup**,
   **Pipeline: Stage View** (Timestamper and Credentials Binding come with the suggested set).
3. *Manage Jenkins → Credentials → (global) → Add*:

   | ID | Kind | Value |
   | --- | --- | --- |
   | `dockerhub-credentials` | Username with password | Docker Hub user + an access token |
   | `ansible-vault-pass` | Secret file | a text file holding the vault password |
   | `prod-ssh-key` | SSH Username with private key | username `ubuntu`, the contents of `inventory-key.pem` |

4. *New Item* → **Pipeline** (name `InventorySystem`):
   - *Triggers*: **GitHub hook trigger for GITScm polling**
   - *Pipeline*: *Pipeline script from SCM* → Git → `https://github.com/ahmedheroo/Inventory_System_Project.git`,
     branch `*/main`, script path `Jenkinsfile`.
5. On GitHub: repository → *Settings → Webhooks → Add webhook*:
   payload URL `http://<dev-elastic-ip>:8080/github-webhook/` (trailing slash), content type
   `application/json`, *Just the push event*.

## 4. Deploying to k3s (by hand)

The Jenkinsfile deploys with Docker Compose (top of this page), not with this playbook. Run it from WSL
with any tag Jenkins pushed:

```bash
ansible-playbook deploy.yml -l dev  -e image_tag=<tag> --ask-vault-pass --private-key ~/.ssh/inventory-key.pem
ansible-playbook deploy.yml -l prod -e image_tag=<tag> --ask-vault-pass --private-key ~/.ssh/inventory-key.pem
```

The playbook creates the `inventory` namespace and the `inventory-secrets` Secret, applies
`k8s/overlays/<env>` with every image pinned to the tag, waits for every rollout, and checks that
`/sign-in` answers. Sign in with `manager`, `clerk` or `viewer` and the environment's
`vault_seed_user_password`.

**Rollback** = deploy an older tag: `deploy.yml -e image_tag=<older tag>`.

## 5. Day-to-day

```bash
kubectl -n inventory get pods                       # on either server, as ubuntu
kubectl -n inventory logs deploy/inventory-api -f
kubectl -n inventory rollout restart deploy/console
kubectl top pods -n inventory; free -h              # memory
```

- SQL Server and RabbitMQ keep their data on `local-path` volumes on the instance disk
  (`/var/lib/rancher/k3s/storage`). Take EBS snapshots of the prod volume for backups.
- The SQL and RabbitMQ passwords are applied only when their volume is first created; changing them in the
  vault later does not change the stored ones (same caveat as with docker compose).
- Everything is plain HTTP. For a real domain, point DNS at the prod Elastic IP and add TLS on Traefik
  (e.g. cert-manager with Let's Encrypt).
