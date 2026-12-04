// ==============================================================================
// Jenkins CI/CD Pipeline — Inventory System
// ==============================================================================
// Pipeline flow:
//   Checkout -> Restore -> Build -> Test -> Docker Build -> Docker Push
//     -> [Deploy Dev -> Approve Prod -> Deploy Prod] (when Ansible is available)
//
// Works in BOTH environments without changes:
//   1. Local containerized Jenkins (`jenkins-ci` on Docker Desktop):
//      Runs .NET SDK via `--volumes-from`, builds & pushes Docker images,
//      and skips EC2 Ansible deploy stages automatically when `ansible-playbook` is absent.
//   2. AWS dev EC2 Jenkins (installed by `infra/ansible/roles/jenkins`):
//      Runs .NET SDK via bind mount, pushes images, deploys dev locally,
//      prompts for approval, and deploys prod over private SSH.
//
// Jenkins credentials required (Manage Jenkins -> Credentials):
//   - dockerhub-credentials : Username with password (Docker Hub user + token)
// Extra credentials required only for AWS EC2 deployments:
//   - ansible-vault-pass    : Secret file (password for infra/ansible/group_vars/*/vault.yml)
//   - prod-ssh-key          : SSH Username with private key (`ubuntu` + EC2 .pem key)

pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '20'))
    }

    // Trigger automatically on GitHub push webhooks (<jenkins>/github-webhook/)
    triggers {
        githubPush()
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

    environment {
        SOLUTION                 = 'InventorySystem.sln'
        DOTNET_IMG               = 'mcr.microsoft.com/dotnet/sdk:8.0'
        DOCKERHUB_CREDENTIALS_ID = 'dockerhub-credentials'
        ANSIBLE_FORCE_COLOR      = 'true'
    }

    stages {
        // ----------------------------------------------------------------------
        // STAGE 1: Checkout code & detect branch, tag, and runtime environment
        // ----------------------------------------------------------------------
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

        // ----------------------------------------------------------------------
        // STAGE 2: Restore, Build, and Test inside .NET 8 SDK container
        // ----------------------------------------------------------------------
        stage('Build & Test') {
            options {
                timeout(time: 30, unit: 'MINUTES')
            }
            stages {
                stage('Restore') {
                    steps {
                        script {
                            runDotnet("restore \"${env.SOLUTION}\"")
                        }
                    }
                }

                stage('Build') {
                    steps {
                        script {
                            runDotnet("build \"${env.SOLUTION}\" --configuration Release --no-restore")
                        }
                    }
                }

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

        // ----------------------------------------------------------------------
        // STAGE 3: Build all 6 application Docker images
        // ----------------------------------------------------------------------
        stage('Docker Build') {
            options {
                timeout(time: 30, unit: 'MINUTES')
            }
            steps {
                withCredentials([usernamePassword(
                    credentialsId: env.DOCKERHUB_CREDENTIALS_ID,
                    usernameVariable: 'DOCKERHUB_USERNAME',
                    passwordVariable: 'DOCKERHUB_PASSWORD'
                )]) {
                    sh '''
                        export DOCKERHUB_USERNAME="${DOCKERHUB_USERNAME}"
                        export IMAGE_TAG="${IMAGE_TAG}"
                        docker compose -f docker-compose.yml build --pull
                    '''
                }
            }
        }

        // ----------------------------------------------------------------------
        // STAGE 4: Push images to Docker Hub (main branch or PUSH_IMAGES=true)
        // ----------------------------------------------------------------------
        stage('Docker Push') {
            when {
                anyOf {
                    environment name: 'IS_MAIN_BRANCH', value: 'true'
                    expression { return params.PUSH_IMAGES }
                }
            }
            options {
                timeout(time: 20, unit: 'MINUTES')
            }
            steps {
                withCredentials([usernamePassword(
                    credentialsId: env.DOCKERHUB_CREDENTIALS_ID,
                    usernameVariable: 'DOCKERHUB_USERNAME',
                    passwordVariable: 'DOCKERHUB_PASSWORD'
                )]) {
                    sh '''
                        set -eu
                        echo "$DOCKERHUB_PASSWORD" | docker login -u "$DOCKERHUB_USERNAME" --password-stdin

                        export DOCKERHUB_USERNAME="${DOCKERHUB_USERNAME}"
                        export IMAGE_TAG="${IMAGE_TAG}"

                        docker compose -f docker-compose.yml push \
                            product-api identity-api inventory-api alert-api reporting-api console

                        # Also publish the build as :latest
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
                    sh 'docker image prune -f --filter "until=72h" || true'
                    sh 'docker builder prune -f --filter "until=72h" || true'
                }
            }
        }

        // ----------------------------------------------------------------------
        // STAGE 5: Deploy to Dev k3s cluster (AWS dev EC2 via Ansible)
        // ----------------------------------------------------------------------
        stage('Deploy Dev') {
            when {
                anyOf {
                    expression { return params.DEPLOY_TARGET in ['dev', 'dev-and-prod'] }
                    allOf {
                        expression { return (params.DEPLOY_TARGET ?: 'auto') == 'auto' }
                        environment name: 'IS_MAIN_BRANCH', value: 'true'
                        environment name: 'HAS_ANSIBLE', value: 'true'
                    }
                }
            }
            options {
                timeout(time: 20, unit: 'MINUTES')
            }
            steps {
                withCredentials([file(credentialsId: 'ansible-vault-pass', variable: 'VAULT_PASS_FILE')]) {
                    dir('infra/ansible') {
                        sh '''
                            ansible-playbook deploy.yml \
                                --limit dev \
                                --connection local \
                                --vault-password-file "$VAULT_PASS_FILE" \
                                -e image_tag="$IMAGE_TAG"
                        '''
                    }
                }
            }
        }

        // ----------------------------------------------------------------------
        // STAGE 6: Manual approval gate before Production rollout
        // ----------------------------------------------------------------------
        stage('Approve Prod') {
            when {
                anyOf {
                    expression { return params.DEPLOY_TARGET == 'dev-and-prod' }
                    allOf {
                        expression { return (params.DEPLOY_TARGET ?: 'auto') == 'auto' }
                        environment name: 'IS_MAIN_BRANCH', value: 'true'
                        environment name: 'HAS_ANSIBLE', value: 'true'
                    }
                }
            }
            options {
                timeout(time: 1, unit: 'DAYS')
            }
            steps {
                input message: "Deploy ${env.IMAGE_TAG} to production?", ok: 'Deploy to prod'
            }
        }

        // ----------------------------------------------------------------------
        // STAGE 7: Deploy to Prod k3s cluster over private SSH (Ansible)
        // ----------------------------------------------------------------------
        stage('Deploy Prod') {
            when {
                anyOf {
                    expression { return params.DEPLOY_TARGET == 'dev-and-prod' }
                    allOf {
                        expression { return (params.DEPLOY_TARGET ?: 'auto') == 'auto' }
                        environment name: 'IS_MAIN_BRANCH', value: 'true'
                        environment name: 'HAS_ANSIBLE', value: 'true'
                    }
                }
            }
            options {
                timeout(time: 20, unit: 'MINUTES')
            }
            steps {
                withCredentials([
                    file(credentialsId: 'ansible-vault-pass', variable: 'VAULT_PASS_FILE'),
                    sshUserPrivateKey(
                        credentialsId: 'prod-ssh-key',
                        keyFileVariable: 'SSH_KEY',
                        usernameVariable: 'SSH_USER'
                    )
                ]) {
                    dir('infra/ansible') {
                        sh '''
                            ansible-playbook deploy.yml \
                                --limit prod \
                                --user "$SSH_USER" \
                                --private-key "$SSH_KEY" \
                                --vault-password-file "$VAULT_PASS_FILE" \
                                -e 'ansible_host={{ private_ip }}' \
                                -e image_tag="$IMAGE_TAG"
                        '''
                    }
                }
            }
        }
    }

    post {
        always {
            deleteDir()
        }
        success {
            echo "Build ${env.IMAGE_TAG} succeeded. (Deploy skipped automatically if Ansible is not installed on this agent.)"
        }
        failure {
            echo "Build ${env.IMAGE_TAG} failed."
        }
    }
}

// Runs a dotnet CLI command inside the .NET 8 SDK container.
// Automatically detects whether Jenkins itself is running inside Docker (--volumes-from)
// or directly on a host VM (-v WORKSPACE:WORKSPACE).
def runDotnet(String dotnetArgs) {
    sh """
        set -eu
        if [ -f /.dockerenv ]; then
            if docker inspect "\$(hostname)" >/dev/null 2>&1; then
                VOL_ARG="--volumes-from \$(hostname)"
            else
                VOL_ARG="--volumes-from jenkins-ci"
            fi
        else
            VOL_ARG="-v \${WORKSPACE}:\${WORKSPACE}"
        fi

        # Pre-create .NET / NuGet / temp directories owned by the Jenkins user so
        # non-root container runs (-u uid:gid) never fail on NuGet-Migrations Mutex.
        mkdir -p "\${WORKSPACE}/.dotnet/.local/share/NuGet/Migrations" \\
                 "\${WORKSPACE}/.nuget/packages" \\
                 "\${WORKSPACE}/.tmp"

        docker run --rm \\
            \${VOL_ARG} \\
            -u "\$(id -u):\$(id -g)" \\
            -w "\${WORKSPACE}" \\
            -e HOME="\${WORKSPACE}/.dotnet" \\
            -e XDG_DATA_HOME="\${WORKSPACE}/.dotnet/.local/share" \\
            -e TMPDIR="\${WORKSPACE}/.tmp" \\
            -e DOTNET_SKIP_FIRST_TIME_EXPERIENCE=1 \\
            -e DOTNET_CLI_TELEMETRY_OPTOUT=1 \\
            -e DOTNET_NOLOGO=1 \\
            -e DOTNET_CLI_HOME="\${WORKSPACE}/.dotnet" \\
            -e NUGET_PACKAGES="\${WORKSPACE}/.nuget/packages" \\
            "\${DOTNET_IMG}" \\
            dotnet ${dotnetArgs}
    """
}
