// Inventory System CI/CD Pipeline:
//   Checkout -> Build & Test -> Docker Build -> Docker Push -> Deploy Dev -> Approve Prod -> Deploy Prod

pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '20'))
    }

    triggers {
        githubPush()
    }

    parameters {
        choice(
            name: 'DEPLOY_TARGET',
            choices: ['dev-and-prod', 'dev', 'none'],
            description: 'Where to deploy after building (none = CI + Docker Build only)'
        )
    }

    environment {
        SOLUTION                 = 'InventorySystem.sln'
        DOTNET_IMG               = 'mcr.microsoft.com/dotnet/sdk:8.0'
        DOCKERHUB_CREDENTIALS_ID = 'dockerhub-credentials'
    }

    stages {
        stage('Checkout') {
            steps {
                script {
                    checkout scm
                    env.GIT_SHORT_SHA = sh(script: 'git rev-parse --short HEAD', returnStdout: true).trim()
                    env.IMAGE_TAG     = "${env.BUILD_NUMBER}-${env.GIT_SHORT_SHA}"
                    echo "Building image tag: ${env.IMAGE_TAG}"
                }
            }
        }

        stage('Build & Test') {
            stages {
                stage('Restore') {
                    steps {
                        script { runDotnet("restore \"${env.SOLUTION}\"") }
                    }
                }
                stage('Build') {
                    steps {
                        script { runDotnet("build \"${env.SOLUTION}\" --configuration Release --no-restore") }
                    }
                }
                stage('Test') {
                    steps {
                        script { runDotnet("test \"${env.SOLUTION}\" --configuration Release --no-build") }
                    }
                }
            }
        }

        stage('Docker Build') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: env.DOCKERHUB_CREDENTIALS_ID,
                    usernameVariable: 'DOCKERHUB_USERNAME',
                    passwordVariable: 'DOCKERHUB_PASSWORD'
                )]) {
                    sh 'docker compose -f docker-compose.yml build --pull'
                }
            }
        }

        stage('Docker Push') {
            when { expression { (params.DEPLOY_TARGET ?: 'dev-and-prod') != 'none' } }
            steps {
                withCredentials([usernamePassword(
                    credentialsId: env.DOCKERHUB_CREDENTIALS_ID,
                    usernameVariable: 'DOCKERHUB_USERNAME',
                    passwordVariable: 'DOCKERHUB_PASSWORD'
                )]) {
                    sh '''
                        set -eu
                        echo "$DOCKERHUB_PASSWORD" | docker login -u "$DOCKERHUB_USERNAME" --password-stdin
                        docker compose -f docker-compose.yml push \
                            product-api identity-api inventory-api alert-api reporting-api console
                    '''
                }
            }
            post {
                always {
                    sh 'docker logout || true'
                }
            }
        }

        stage('Deploy Dev') {
            when { expression { (params.DEPLOY_TARGET ?: 'dev-and-prod') in ['dev', 'dev-and-prod'] } }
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

        stage('Approve Prod') {
            when { expression { (params.DEPLOY_TARGET ?: 'dev-and-prod') == 'dev-and-prod' } }
            options { timeout(time: 1, unit: 'DAYS') }
            steps {
                input message: "Deploy ${env.IMAGE_TAG} to production?", ok: 'Deploy to prod'
            }
        }

        stage('Deploy Prod') {
            when { expression { (params.DEPLOY_TARGET ?: 'dev-and-prod') == 'dev-and-prod' } }
            steps {
                withCredentials([
                    file(credentialsId: 'ansible-vault-pass', variable: 'VAULT_PASS_FILE'),
                    sshUserPrivateKey(credentialsId: 'prod-ssh-key', keyFileVariable: 'SSH_KEY', usernameVariable: 'SSH_USER')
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
        always  { deleteDir() }
        success { echo "Build ${env.IMAGE_TAG} succeeded." }
        failure { echo "Build ${env.IMAGE_TAG} failed." }
    }
}

// Runs dotnet inside the .NET 8 SDK container using the Jenkins workspace.
def runDotnet(String dotnetArgs) {
    sh """
        set -eu
        HOST_UID="\$(id -u)"
        HOST_GID="\$(id -g)"
        mkdir -p "\${WORKSPACE}/.dotnet" "\${WORKSPACE}/.nuget/packages"

        docker run --rm \\
            -v "\${WORKSPACE}:\${WORKSPACE}" \\
            -w "\${WORKSPACE}" \\
            -e HOME="\${WORKSPACE}/.dotnet" \\
            -e NUGET_PACKAGES="\${WORKSPACE}/.nuget/packages" \\
            -e HOST_UID="\${HOST_UID}" \\
            -e HOST_GID="\${HOST_GID}" \\
            "\${DOTNET_IMG}" \\
            sh -c 'dotnet ${dotnetArgs}; rc=\$?; chown -R "\$HOST_UID:\$HOST_GID" .; exit \$rc'
    """
}
