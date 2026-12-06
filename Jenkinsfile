
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'orders-api'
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
