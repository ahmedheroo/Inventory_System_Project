// CI/CD for InventorySystem. Runs on the Jenkins installed on the dev EC2.
//
//   build + test -> docker build -> push to Docker Hub -> deploy dev (docker compose) -> smoke test
//     -> approve -> deploy prod (kubectl apply -k on k3s) -> smoke test prod
//
// Jenkins credentials used (Manage Jenkins -> Credentials):
//   dockerhub-credentials   Username with password  Docker Hub user + access token
//   inventory-dev-env       Secret file             the dev server's .env (see .env.example)
//   prod-kubeconfig         Secret file             kubeconfig of the prod k3s cluster (private IP)
//   inventory-prod-secrets  Secret file             KEY=VALUE lines for the inventory-secrets Secret
//
// Other branches stop after Docker Build. On `main` the images are pushed, then the dev stack in
// /opt/inventory on this same server is updated to the new tag with docker compose and health-checked.
// Prod waits for a manual approval. Setup: docs/deployment.md.

pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '20'))
    }

    // Start a build when GitHub sends a push webhook (GitHub plugin; webhook URL: <jenkins>/github-webhook/).
    triggers {
        githubPush()
    }

    parameters {
        booleanParam(name: 'PUSH_IMAGES', defaultValue: false,
                     description: 'Push images to Docker Hub even when not building main (no deploy).')
    }

    environment {
        SOLUTION                    = 'InventorySystem.sln'
        DOTNET_CLI_TELEMETRY_OPTOUT = '1'
        DOTNET_NOLOGO               = '1'
        DOTNET_CLI_HOME             = "${WORKSPACE}/.dotnet"
        NUGET_PACKAGES              = "${WORKSPACE}/.nuget/packages"
        DOCKERHUB_CREDENTIALS_ID    = 'dockerhub-credentials'
        // Where the dev stack lives on this server (one-time: sudo mkdir /opt/inventory &&
        // sudo chown jenkins: /opt/inventory). A fixed project name keeps the containers and volumes
        // the same whichever folder compose is run from.
        DEPLOY_DIR                  = '/InventoryPublish'
        COMPOSE_PROJECT_NAME        = 'inventory'
        // The image names the k8s/base manifests use; Deploy Prod points each at Docker Hub + this tag.
        // Public HTTPS hostname of prod (same as the host in k8s/overlays/prod/kustomization.yaml).
        PROD_DOMAIN                 = 'inventorysystem.ahmed-hassan.site'
        APP_IMAGES                  ='inventory-product-api inventory-identity-api inventory-inventory-api inventory-alert-api inventory-reporting-api inventory-console'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                script {
                    env.GIT_SHORT_SHA = sh(script: 'git rev-parse --short HEAD', returnStdout: true).trim()
                    env.IMAGE_TAG     = "${env.BUILD_NUMBER}-${env.GIT_SHORT_SHA}"
                }
                echo "Image tag: ${env.IMAGE_TAG}"
            }
        }

        stage('Build & Test') {
            options {
                timeout(time: 30, unit: 'MINUTES')
            }
            // Runs on the Jenkins host with the .NET 8 SDK installed there (`sudo apt install dotnet-sdk-8.0`).
            // Running the SDK in a `docker { image 'mcr.microsoft.com/dotnet/sdk:8.0' }` agent fails: Jenkins
            // starts that container as the jenkins uid, and the CLI's first run then cannot create its
            // 'NuGet-Migrations' named mutex (IOException), even with a fresh /tmp.
            stages {
                stage('Restore') {
                    steps {
                        sh 'dotnet restore "$SOLUTION"'
                    }
                }
                stage('Build') {
                    steps {
                        sh 'dotnet build "$SOLUTION" --configuration Release --no-restore'
                    }
                }
                stage('Test') {
                    steps {
                        sh '''
                            dotnet test "$SOLUTION" \
                                --configuration Release \
                                --no-build \
                                --logger "trx;LogFilePrefix=results" \
                                --results-directory TestResults
                        '''
                    }
                    post {
                        always {
                            archiveArtifacts allowEmptyArchive: true, artifacts: 'TestResults/**/*.trx'
                        }
                    }
                }
            }
        }

        stage('Docker Build') {
            options {
                timeout(time: 30, unit: 'MINUTES')
            }
            steps {
                withCredentials([usernamePassword(credentialsId: env.DOCKERHUB_CREDENTIALS_ID,
                                                  usernameVariable: 'DOCKERHUB_USERNAME',
                                                  passwordVariable: 'DOCKERHUB_PASSWORD')]) {
                    sh 'docker compose -f docker-compose.yml build --pull'
                }
            }
        }

        stage('Docker Push') {
            when {
                anyOf {
                    branch 'main'
                    expression { return params.PUSH_IMAGES }
                }
            }
            options {
                timeout(time: 20, unit: 'MINUTES')
            }
            steps {
                withCredentials([usernamePassword(credentialsId: env.DOCKERHUB_CREDENTIALS_ID,
                                                  usernameVariable: 'DOCKERHUB_USERNAME',
                                                  passwordVariable: 'DOCKERHUB_PASSWORD')]) {
                    sh '''
                        echo "$DOCKERHUB_PASSWORD" | docker login -u "$DOCKERHUB_USERNAME" --password-stdin
                        docker compose -f docker-compose.yml push \
                            product-api identity-api inventory-api alert-api reporting-api console

                        # Also publish the build as :latest.
                        for repo in inventory-product-api inventory-identity-api inventory-inventory-api \
                                    inventory-alert-api inventory-reporting-api inventory-console; do
                            docker tag  "$DOCKERHUB_USERNAME/$repo:$IMAGE_TAG" "$DOCKERHUB_USERNAME/$repo:latest"
                            docker push "$DOCKERHUB_USERNAME/$repo:latest"
                        done
                    '''
                }
            }
            post {
                always {
                    sh 'docker logout || true'
                    // The dev EC2 has a 30 GB disk: drop old build layers and untagged images.
                    sh 'docker image prune -f --filter "until=72h" || true'
                    sh 'docker builder prune -f --filter "until=72h" || true'
                }
            }
        }

        // Jenkins runs on the dev EC2 itself, so deploying dev is just docker compose on this machine:
        // copy the compose file, the monitoring config and the .env to DEPLOY_DIR, pin the tag that was
        // just pushed, and let compose recreate only the containers whose image changed.
        stage('Deploy Dev') {
            when {
                branch 'main'
            }
            options {
                timeout(time: 15, unit: 'MINUTES')
            }
            steps {
                withCredentials([file(credentialsId: 'inventory-dev-env', variable: 'ENV_FILE')]) {
                    sh '''
                        set -eu
                        mkdir -p "$DEPLOY_DIR"
                        cp docker-compose.yml "$DEPLOY_DIR/"
                        rm -rf "$DEPLOY_DIR/monitoring"
                        cp -r monitoring "$DEPLOY_DIR/"

                        # The .env from Jenkins, with IMAGE_TAG pinned to this build, so a later
                        # `docker compose up -d` run by hand in DEPLOY_DIR keeps the same version.
                        grep -v '^IMAGE_TAG=' "$ENV_FILE" > "$DEPLOY_DIR/.env" || true
                        echo "IMAGE_TAG=$IMAGE_TAG" >> "$DEPLOY_DIR/.env"
                        chmod 600 "$DEPLOY_DIR/.env"

                        cd "$DEPLOY_DIR"
                        # The app images were built on this host, so nothing has to be pulled for them;
                        # SQL Server, RabbitMQ and the monitoring images are pulled the first time only.
                        docker compose up -d --no-build --remove-orphans
                        docker compose ps
                    '''
                }
            }
        }

        // Fails the build if any app does not answer within ~2.5 minutes (SQL Server needs a while on
        // first start). Then shows the container states and the last log lines of the broken one.
        stage('Smoke Test') {
            when {
                branch 'main'
            }
            options {
                timeout(time: 10, unit: 'MINUTES')
            }
            steps {
                sh '''
                    check() {
                        name=$1
                        url=$2
                        for i in $(seq 1 30); do
                            if curl -fsS -o /dev/null --max-time 5 "$url"; then
                                echo "OK    $name  $url"
                                return 0
                            fi
                            sleep 5
                        done
                        echo "FAIL  $name  $url"
                        cd "$DEPLOY_DIR" && docker compose ps && docker compose logs --tail 50 "$name"
                        return 1
                    }

                    failed=0
                    check product-api   http://localhost:5251/health  || failed=1
                    check identity-api  http://localhost:5402/health  || failed=1
                    check inventory-api http://localhost:5102/health  || failed=1
                    check alert-api     http://localhost:5212/health  || failed=1
                    check reporting-api http://localhost:5312/health  || failed=1
                    check console       http://localhost:5159/sign-in || failed=1
                    exit $failed
                '''
            }
        }

        // A person has to click "Deploy to prod" on the build page. Nobody answering within 30 minutes
        // (or clicking Abort) skips prod and the build still ends green; the wait is kept short because
        // builds don't run concurrently, so a waiting build holds up the next push.
        stage('Approve Prod') {
            when {
                branch 'main'
            }
            steps {
                script {
                    try {
                        timeout(time: 30, unit: 'MINUTES') {
                            input message: "Deploy ${env.IMAGE_TAG} to production?", ok: 'Deploy to prod'
                        }
                        env.DEPLOY_PROD = 'true'
                    } catch (err) {
                        env.DEPLOY_PROD = 'false'
                        echo "Prod deploy skipped: not approved (${err})."
                    }
                }
            }
        }

        // Prod is a single-node k3s cluster on its own EC2. kubectl here talks to its API (port 6443,
        // private IP, opened only to the dev security group) with the kubeconfig credential.
        stage('Deploy Prod') {
            when {
                allOf {
                    branch 'main'
                    expression { return env.DEPLOY_PROD == 'true' }
                }
            }
            options {
                timeout(time: 30, unit: 'MINUTES')
            }
            steps {
                withCredentials([
                    file(credentialsId: 'prod-kubeconfig', variable: 'KUBECONFIG'),
                    file(credentialsId: 'inventory-prod-secrets', variable: 'PROD_SECRETS'),
                    usernamePassword(credentialsId: env.DOCKERHUB_CREDENTIALS_ID,
                                     usernameVariable: 'DOCKERHUB_USERNAME',
                                     passwordVariable: 'DOCKERHUB_PASSWORD')
                ]) {
                    sh '''
                        set -eu

                        # A throwaway overlay on top of k8s/overlays/prod that pins every app image to
                        # the tag this build pushed.
                        mkdir -p k8s/release
                        {
                            echo 'apiVersion: kustomize.config.k8s.io/v1beta1'
                            echo 'kind: Kustomization'
                            echo 'resources:'
                            echo '  - ../overlays/prod'
                            echo 'images:'
                            for img in $APP_IMAGES; do
                                echo "  - name: $img"
                                echo "    newName: docker.io/$DOCKERHUB_USERNAME/$img"
                                echo "    newTag: $IMAGE_TAG"
                            done
                        } > k8s/release/kustomization.yaml
                        cat k8s/release/kustomization.yaml

                        # The KEY=VALUE credential file, minus a Windows BOM and CRLF line endings (a file
                        # saved in Notepad would otherwise put a hidden \\r at the end of every password).
                        SECRETS_FILE="$WORKSPACE/.prod-secrets.env"
                        trap 'rm -f "$SECRETS_FILE"' EXIT
                        sed -e '1s/^\\xEF\\xBB\\xBF//' -e 's/\\r$//' "$PROD_SECRETS" > "$SECRETS_FILE"

                        # Fail now, with a clear message, rather than with pods stuck in
                        # CreateContainerConfigError: every key the manifests read must be there.
                        missing=''
                        for k in MSSQL_SA_PASSWORD RABBITMQ_USER RABBITMQ_PASSWORD JWT_SIGNING_KEY \
                                 SEED_USER_PASSWORD SEED_SERVICE_SECRET GRAFANA_ADMIN_PASSWORD; do
                            grep -q "^$k=." "$SECRETS_FILE" || missing="$missing $k"
                        done
                        if [ -n "$missing" ]; then
                            echo "inventory-prod-secrets is missing (or has an empty value for):$missing"
                            echo "Each line must be KEY=VALUE: no spaces around '=', no quotes."
                            exit 1
                        fi

                        # The same rules the apps enforce at startup (JwtOptions, PasswordHasher), so a bad
                        # value fails here instead of as a CrashLoopBackOff after a 5-minute rollout wait.
                        val() { sed -n "s/^$1=//p" "$SECRETS_FILE" | head -n 1; }
                        bad=''
                        [ "$(val JWT_SIGNING_KEY | wc -m)" -gt 32 ] || bad="$bad JWT_SIGNING_KEY(min 32 chars)"
                        [ "$(val JWT_SIGNING_KEY)" != 'inventory-development-signing-key-32-bytes-long' ] \\
                            || bad="$bad JWT_SIGNING_KEY(is the published development key)"
                        [ "$(val SEED_USER_PASSWORD | wc -m)" -gt 12 ] || bad="$bad SEED_USER_PASSWORD(min 12 chars)"
                        [ "$(val SEED_SERVICE_SECRET | wc -m)" -gt 12 ] || bad="$bad SEED_SERVICE_SECRET(min 12 chars)"
                        if [ -n "$bad" ]; then
                            echo "inventory-prod-secrets has values the services will refuse:$bad"
                            exit 1
                        fi

                        # Namespace and the inventory-secrets Secret first, so the pods find it when they start.
                        kubectl create namespace inventory --dry-run=client -o yaml | kubectl apply -f -
                        kubectl -n inventory create secret generic inventory-secrets \
                            --from-env-file="$SECRETS_FILE" --dry-run=client -o yaml | kubectl apply -f -

                        kubectl apply -k k8s/release

                        for s in sqlserver rabbitmq; do
                            kubectl -n inventory rollout status "statefulset/$s" --timeout=600s
                        done
                        for d in product-api identity-api inventory-api alert-api reporting-api console \
                                 blackbox-exporter prometheus grafana; do
                            kubectl -n inventory rollout status "deployment/$d" --timeout=300s
                        done
                    '''
                }
            }
            post {
                failure {
                    withCredentials([file(credentialsId: 'prod-kubeconfig', variable: 'KUBECONFIG')]) {
                        sh 'kubectl -n inventory get pods -o wide || true'
                        sh 'kubectl -n inventory get events --sort-by=.lastTimestamp | tail -n 30 || true'
                    }
                }
            }
        }

        // The console's sign-in page must answer through k3s' Traefik ingress (port 80 on the prod node).
        stage('Smoke Test Prod') {
            when {
                allOf {
                    branch 'main'
                    expression { return env.DEPLOY_PROD == 'true' }
                }
            }
            options {
                timeout(time: 5, unit: 'MINUTES')
            }
            steps {
                withCredentials([file(credentialsId: 'prod-kubeconfig', variable: 'KUBECONFIG')]) {
                    sh '''
                        # The prod host is the one in the kubeconfig's server URL (https://<ip>:6443).
                        # The ingress only answers for PROD_DOMAIN, so curl sends that name but connects to
                        # the private IP (--resolve). -k: this checks the app; the certificate is checked below.
                        host=$(kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}' \
                               | sed -E 's#^https?://([^:/]+).*#\\1#')
                        url="https://$PROD_DOMAIN/sign-in"
                        ok=''
                        for i in $(seq 1 30); do
                            if curl -fsS -k -o /dev/null --max-time 5 --resolve "$PROD_DOMAIN:443:$host" "$url"; then
                                ok=1
                                break
                            fi
                            sleep 5
                        done
                        if [ -z "$ok" ]; then
                            echo "FAIL  prod console  $url (via $host)"
                            kubectl -n inventory get pods,ingress,certificate || true
                            exit 1
                        fi
                        echo "OK    prod console  $url (via $host)"

                        # Not fatal: the first deploy can finish before Let's Encrypt has issued the certificate.
                        if kubectl -n inventory wait --for=condition=Ready certificate/console-tls --timeout=120s; then
                            echo "OK    TLS certificate console-tls is issued"
                        else
                            echo "WARN  TLS certificate console-tls is not ready yet:"
                            kubectl -n inventory describe certificate console-tls | tail -n 15 || true
                        fi
                    '''
                }
            }
        }
    }

    post {
        always {
            cleanWs(deleteDirs: true, notFailBuild: true)
        }
        success {
            echo "Build ${env.IMAGE_TAG} succeeded."
        }
        failure {
            echo "Build ${env.IMAGE_TAG} failed."
        }
    }
}
