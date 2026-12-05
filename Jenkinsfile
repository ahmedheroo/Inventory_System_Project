// CI/CD for InventorySystem. Runs on the Jenkins installed on the dev EC2.
//
//   build + test -> docker build -> push to Docker Hub -> deploy dev (docker compose) -> smoke test
//
// Jenkins credentials used (Manage Jenkins -> Credentials):
//   dockerhub-credentials  Username with password  Docker Hub user + access token
//   inventory-dev-env      Secret file             the dev server's .env (see .env.example)
//
// Other branches stop after Docker Build. On `main` the images are pushed, then the dev stack in
// /opt/inventory on this same server is updated to the new tag with docker compose and health-checked.
// Prod is not deployed by this pipeline yet (docs/deployment.md).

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

        // Prod (later): add an `input` approval stage, then a Deploy Prod stage that copies the same
        // files plus a prod .env to the prod server over SSH (SSH Agent plugin) and runs the same
        // `docker compose up -d --no-build` there. See docs/deployment.md.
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
