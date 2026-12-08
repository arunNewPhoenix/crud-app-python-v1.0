pipeline {
    agent any

    environment {
        IMAGE_NAME = 'orders-api'
        DOCKERHUB_REPO = 'arun19216801/orders-api'
    }

    options {
        timestamps()
        disableConcurrentBuilds()
        timeout(time: 20, unit: 'MINUTES')
        skipDefaultCheckout(true)
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm

                script {
                    env.GIT_COMMIT_SHORT = sh(
                        script: 'git rev-parse --short=7 HEAD',
                        returnStdout: true
                    ).trim()

                    env.IMAGE_TAG =
                        "${env.BUILD_NUMBER}-${env.GIT_COMMIT_SHORT}"
                }

                sh 'git log -1 --oneline'
            }
        }

        stage('Prepare Python') {
            steps {
                sh '''
                    set -e

                    python3 --version
                    python3 -m venv .venv

                    .venv/bin/python -m pip install --upgrade pip

                    if [ -f requirements.txt ]; then
                        .venv/bin/python -m pip install -r requirements.txt
                    fi

                    if [ -f requirements-dev.txt ]; then
                        .venv/bin/python -m pip install -r requirements-dev.txt
                    fi

                    .venv/bin/python -m pip install ruff pytest
                '''
            }
        }

        stage('Code Quality - Ruff') {
            steps {
                sh '''
                    set -e
                    .venv/bin/python -m ruff check .
                    .venv/bin/python -m ruff format --check .
                '''
            }
        }

        stage('Unit Tests - Pytest') {
            steps {
                sh '.venv/bin/python -m pytest -v --junitxml=test-results.xml'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    set -e

                    echo "Building Docker image..."

                    docker build \
                        --pull \
                        -t ${IMAGE_NAME}:${IMAGE_TAG} .

                    echo "Docker image built successfully."

                    docker image inspect ${IMAGE_NAME}:${IMAGE_TAG}
                '''
            }
        }

  
stage('Security Scan - Trivy') {
    steps {
        sh '''
            set -e
            echo "=== Scanning orders-api:${IMAGE_TAG} (Report HIGH & CRITICAL) ==="
            trivy image \
              --cache-dir "${WORKSPACE}/.trivy-cache" \
              --scanners vuln \
              --severity HIGH,CRITICAL \
              --ignore-unfixed \
              --no-progress \
              orders-api:${IMAGE_TAG}

            echo "=== Enforcing Gate: Fail on Fixable CRITICAL Vulnerabilities ==="
            trivy image \
              --cache-dir "${WORKSPACE}/.trivy-cache" \
              --scanners vuln \
              --severity CRITICAL \
              --ignore-unfixed \
              --exit-code 1 \
              --no-progress \
              orders-api:${IMAGE_TAG}
        '''
    }
}

        stage('Push to Docker Hub') {
            when {
                branch 'master'
            }

            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKERHUB_USERNAME',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    )
                ]) {
                    sh '''
                        set -e

                        echo "Preparing Docker Hub image..."

                        docker tag \
                            ${IMAGE_NAME}:${IMAGE_TAG} \
                            ${DOCKERHUB_REPO}:${TAG_NAME}

                        docker tag \
                            ${IMAGE_NAME}:${IMAGE_TAG} \
                            ${DOCKERHUB_REPO}:latest

                        echo "Authenticating with Docker Hub..."

                        printf '%s' "$DOCKERHUB_TOKEN" | \
                            docker login \
                            --username "$DOCKERHUB_USERNAME" \
                            --password-stdin

                        echo "Pushing image..."

                        docker push ${DOCKERHUB_REPO}:${TAG_NAME}
                        docker push ${DOCKERHUB_REPO}:latest

                        docker logout

                        echo "Image published successfully."
                    '''
                }
            }
        }

    }

    post {
        always {
            junit allowEmptyResults: true,
                  testResults: 'test-results.xml'
        }

        success {
            echo "CI pipeline completed successfully."
            echo "Docker image: ${IMAGE_NAME}:${IMAGE_TAG}"
        }

        failure {
            echo 'Pipeline failed. Check the stage logs.'
        }

        cleanup {
            echo 'Pipeline execution finished.'
        }
    }
}