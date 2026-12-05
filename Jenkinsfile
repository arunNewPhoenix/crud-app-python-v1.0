
pipeline {
    agent any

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

                sh '''
                    echo "Repository checked out successfully"
                    git log -1 --oneline
                '''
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
                    .venv/bin/python -m ruff check .
                '''
            }
        }

        stage('Unit Tests - Pytest') {
            steps {
                sh '''
                    .venv/bin/python -m pytest -v --junitxml=test-results.xml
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
            echo 'CI pipeline completed successfully.'
        }

        failure {
            echo 'CI pipeline failed. Check the stage logs.'
        }

        cleanup {
            echo 'CI pipeline execution finished.'
        }
    }
}
