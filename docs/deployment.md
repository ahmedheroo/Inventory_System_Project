# Deployment

The pipeline deploys **dev** with **Docker Compose** on the same EC2 instance that runs Jenkins.
After a manual approval, it deploys **prod** to a **k3s** (Kubernetes) cluster on a second EC2 instance,
using `kubectl`. The Ansible + Vault setup further down is kept in the repository but is **not used by
the Jenkinsfile**.

```
GitHub push (main) ──webhook──▶ Jenkins (dev EC2)
                                 ├─ dotnet restore / build / test     (SDK on the host)
                                 ├─ docker compose build / push  ──▶ Docker Hub  <user>/inventory-*:<build>-<sha> (+ latest)
                                 ├─ Deploy Dev: docker compose up -d in /opt/inventory  (same server)
                                 ├─ Smoke Test: curl every /health and the console's /sign-in
                                 ├─ Approve Prod: someone clicks "Deploy to prod" (30 min, else skipped)
                                 ├─ Deploy Prod: kubectl apply -k (overlays/prod + pinned tag) ──▶ k3s on prod EC2
                                 └─ Smoke Test Prod: /sign-in through the ingress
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

## Prod deploy on Kubernetes (k3s)

Prod is a second EC2 instance running **k3s**, a single-node Kubernetes cluster. Jenkins (on the dev EC2)
deploys to it with `kubectl` after someone approves the build. It uses the manifests in
[`k8s/base`](../k8s/base) plus the [`k8s/overlays/prod`](../k8s/overlays/prod) overlay, which sets
`ASPNETCORE_ENVIRONMENT=Production`.

```
... Smoke Test (dev) ─▶ Approve Prod (click, 30 min) ─▶ Deploy Prod: kubectl apply -k ─▶ Smoke Test Prod
                                                         (Jenkins ──6443, private IP──▶ k3s on prod EC2)
```

### One-time setup

**1. Prod EC2** (AWS console)
- Ubuntu Server 24.04, **t3.medium** (4 GB), 30 GiB gp3, the same key pair, and an Elastic IP.
- New security group `inventory-prod`:

  | Port | From | Why |
  | --- | --- | --- |
  | 22 | *My IP* | SSH |
  | 80 | `0.0.0.0/0` | redirect to HTTPS, and Let's Encrypt's HTTP-01 check (must stay open) |
  | 443 | `0.0.0.0/0` (or *My IP*) | the console and Grafana over HTTPS, through k3s' Traefik ingress |
  | 6443 | the security group **`inventory-dev`** | Jenkins → Kubernetes API (private IP only) |

  Never open 6443 to the internet, and never open 1433, 5672 or 15672.

**2. Install k3s on prod** (SSH in as `ubuntu`)

```bash
# 4 GB swap: SQL Server alone may use 2 GB
sudo fallocate -l 4G /swapfile && sudo chmod 600 /swapfile && sudo mkswap /swapfile && sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

curl -sfL https://get.k3s.io | sh -
sudo k3s kubectl get nodes                  # STATUS Ready after ~30 s
hostname -I | awk '{print $1}'              # the private IP, e.g. 172.31.x.y
sudo cat /etc/rancher/k3s/k3s.yaml          # the kubeconfig: copy it
```

**3. kubeconfig** — paste that file into a text file on your PC, for example `prod-kubeconfig.yaml`.
Change `server: https://127.0.0.1:6443` to `server: https://<prod-private-ip>:6443`. k3s' certificate
already covers the private IP.

**4. Jenkins host (dev EC2)**: install kubectl, then check that Jenkins can reach the cluster

```bash
sudo snap install kubectl --classic
# copy prod-kubeconfig.yaml to the dev server, then:
KUBECONFIG=./prod-kubeconfig.yaml kubectl get nodes      # must list the prod node
```

If it times out, the 6443 rule in `inventory-prod` is missing or doesn't point at the `inventory-dev`
group.

**5. Jenkins credentials** — *Manage Jenkins → Credentials → (global) → Add*, both of kind **Secret file**:

| ID | File |
| --- | --- |
| `prod-kubeconfig` | `prod-kubeconfig.yaml` from step 3 |
| `inventory-prod-secrets` | a text file like the one below: `KEY=VALUE` lines, **no quotes**, your own values |

```
MSSQL_SA_PASSWORD=<strong: upper+lower+digit+symbol, 8+ chars>
RABBITMQ_USER=inventory
RABBITMQ_PASSWORD=<random>
JWT_SIGNING_KEY=<random, at least 32 characters, NOT the development key>
SEED_USER_PASSWORD=<password of manager/clerk/viewer on prod>
SEED_SERVICE_SECRET=<random>
GRAFANA_ADMIN_PASSWORD=<random>
```

`openssl rand -base64 48` makes a good random value. Production refuses to start with the published
development JWT key.

**6. Docker Hub**: the `inventory-*` repositories must be **public**, because the cluster pulls them
without a login.

**7. Domain and HTTPS**

Prod is served at **`https://inventorysystem.ahmed-hassan.site`**. cert-manager gets the certificate
from Let's Encrypt and renews it automatically. The hostname is written in
[`k8s/overlays/prod/kustomization.yaml`](../k8s/overlays/prod/kustomization.yaml) (twice) and as
`PROD_DOMAIN` in the [Jenkinsfile](../Jenkinsfile); change all three to use another domain.

1. DNS (Namecheap → *Advanced DNS*): an **A record**, host `inventorysystem`, value = the prod
   Elastic IP. Check that public DNS has it:
   `nslookup inventorysystem.ahmed-hassan.site 8.8.8.8`.
2. Security group `inventory-prod`: inbound **443** from `0.0.0.0/0`. Port 80 must stay open: Let's
   Encrypt validates over it, and visitors are redirected from it to HTTPS.
3. Install cert-manager on prod, once:

   ```bash
   sudo k3s kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.21.3/cert-manager.yaml
   sudo k3s kubectl -n cert-manager rollout status deploy/cert-manager-webhook --timeout=180s
   ```

   Any current release from the [releases page](https://github.com/cert-manager/cert-manager/releases)
   works. Until cert-manager is installed, *Deploy Prod* fails with
   `no matches for kind "ClusterIssuer"`.

What the overlay adds:
- a `ClusterIssuer` named `letsencrypt-prod`;
- the hostname, plus a `tls` section (Secret `console-tls`), on the console Ingress;
- a Traefik `Middleware` that redirects HTTP to HTTPS;
- Grafana's public root URL.

The first certificate usually arrives within a minute or two of the deploy. Check it with:

```bash
sudo k3s kubectl -n inventory get certificate                  # READY = True
sudo k3s kubectl -n inventory describe certificate console-tls  # events, if not ready
```

If it stays not ready:
- DNS doesn't point at the prod Elastic IP yet;
- port 80 is closed;
- the name in the overlay doesn't match the DNS record.

Let's Encrypt limits failed attempts. While debugging, you can switch the issuer's `server` to the
staging URL (see the comment in `cluster-issuer.yaml`).

### What happens on every push to `main`

After the dev smoke test, the build pauses on **Approve Prod**. Open the build (or the *Stage View*) and
click **Deploy to prod**.
- **Abort**, or no answer within 30 minutes, skips prod. The build still ends green.
- Builds don't run in parallel, so the next push waits while a build is paused here.

**Deploy Prod** then:
1. writes `k8s/release/kustomization.yaml`, which is `overlays/prod` with each app image pinned to
   `docker.io/<user>/inventory-*:<build>-<sha>`;
2. creates the `inventory` namespace and the `inventory-secrets` Secret from `inventory-prod-secrets`;
3. runs `kubectl apply -k k8s/release` and waits for every StatefulSet and Deployment to finish rolling
   out. On failure the log shows the pods and the latest events.

**Smoke Test Prod** waits for `https://inventorysystem.ahmed-hassan.site/sign-in` to answer through the
ingress; it connects to the private IP using `curl --resolve`. It then reports whether the TLS
certificate is ready. A certificate that is not ready yet is only a warning, not a failure.

Then open `https://inventorysystem.ahmed-hassan.site/`, and sign in with `SEED_USER_PASSWORD`. Grafana
is at `/grafana`.

### Day-to-day on prod

```bash
sudo k3s kubectl -n inventory get pods
sudo k3s kubectl -n inventory logs deploy/inventory-api -f
sudo k3s kubectl -n inventory rollout restart deploy/console    # e.g. after changing a secret
```

- **Changing a secret**: update the `inventory-prod-secrets` credential. The next deploy updates the
  Secret, but running pods only pick it up after a `rollout restart`. `MSSQL_SA_PASSWORD` and the
  RabbitMQ password are stored in their volumes the first time they are created; changing them later
  doesn't change the stored ones.
- **Rollback**:
  - Run `sudo k3s kubectl -n inventory rollout undo deploy/<name>` for each app, to go back one release.
  - Or pin an older tag:
    `sudo k3s kubectl -n inventory set image deploy/console console=docker.io/<user>/inventory-console:<old-tag>`
    (the container name is the same as the Deployment's).
  - The next approved deploy pins the new tag again.
- **Data**: SQL Server and RabbitMQ keep their data on `local-path` volumes on the instance disk. Take EBS
  snapshots for backups.

---

# Parked: AWS EC2 + Ansible + k3s

> Everything below is the earlier design, which used Ansible + Vault for both environments. The
> Jenkinsfile no longer calls Ansible, so the `ansible-vault-pass` and `prod-ssh-key` credentials are not
> needed. Prod still uses the same `k8s/` manifests, deployed by Jenkins with kubectl (see above).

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
