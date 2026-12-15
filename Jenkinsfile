pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        IMAGE_NAME = 'devops-app'
        IMAGE_TAG  = '1.0'
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out source code from GitHub'
                checkout scm
                sh 'git log -1 --oneline'
            }
        }

        stage('Test') {
            steps {
                echo 'Running Flask tests using Python 3.11'

                withEnv([
                    'SECRET_KEY=jenkins-ci-only-secret',
                    'ADMIN_USERNAME=ci-admin',
                    'ADMIN_PASSWORD_HASH=ci-placeholder-hash',
                    'DB_HOST=127.0.0.1',
                    'DB_PORT=3306',
                    'DB_USER=ci-user',
                    'DB_PASSWORD=ci-password',
                    'DB_NAME=ci-db'
                ]) {
                    sh '''
                        set -eu

                        case "$WORKSPACE" in
                            /var/jenkins_home/*) ;;
                            *)
                                echo "Unexpected workspace path: $WORKSPACE"
                                exit 1
                                ;;
                        esac

                        WORKSPACE_SUBPATH="${WORKSPACE#/var/jenkins_home/}"

                        docker run --rm \
                          --mount "type=volume,source=jenkins_home,target=/workspace,volume-subpath=$WORKSPACE_SUBPATH,readonly" \
                          --workdir /workspace \
                          -e SECRET_KEY \
                          -e ADMIN_USERNAME \
                          -e ADMIN_PASSWORD_HASH \
                          -e DB_HOST \
                          -e DB_PORT \
                          -e DB_USER \
                          -e DB_PASSWORD \
                          -e DB_NAME \
                          python:3.11-slim \
                          sh -c '
                            python -m venv /tmp/ci-venv &&
                            /tmp/ci-venv/bin/pip install --no-cache-dir -r requirements.txt &&
                            /tmp/ci-venv/bin/python -m pytest -p no:cacheprovider -v
                          '
                    '''
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Flask Docker image'

                sh '''
                    set -eu
                    docker build -t "$IMAGE_NAME:$IMAGE_TAG" .
                    docker images "$IMAGE_NAME"
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                echo 'Publishing application image to Docker Hub'

                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKERHUB_USERNAME',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    )
                ]) {
                    sh '''
                        set -eu
                        set +x

                        export DOCKER_CONFIG="$(mktemp -d)"
                        trap 'docker logout >/dev/null 2>&1 || true; rm -rf "$DOCKER_CONFIG"' EXIT

                        echo "$DOCKERHUB_TOKEN" | docker login \
                          --username "$DOCKERHUB_USERNAME" \
                          --password-stdin

                        docker tag "$IMAGE_NAME:$IMAGE_TAG" \
                          "$DOCKERHUB_USERNAME/$IMAGE_NAME:$IMAGE_TAG"

                        docker push \
                          "$DOCKERHUB_USERNAME/$IMAGE_NAME:$IMAGE_TAG"
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'CI pipeline completed successfully!'
        }

        failure {
            echo 'CI pipeline failed. Review the console output.'
        }

        always {
            echo 'Jenkins pipeline execution finished.'
        }
    }
}
