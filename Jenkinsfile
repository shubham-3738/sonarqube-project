
pipeline {
    agent any

    tools {
        // Configured under Manage Jenkins -> Tools
        // Must match your scanner installation name
        // We invoke it explicitly using tool() below.
    }

    stages {

        stage('Check Environment') {
            steps {
                sh '''
                    echo "Checking Python..."
                    python3 --version

                    echo "Checking Git..."
                    git --version

                    echo "Checking SonarScanner configuration..."
                '''
            }
        }

        stage('Setup Python Environment') {
            steps {
                sh '''
                    python3 -m venv .venv

                    .venv/bin/python -m pip install --upgrade pip

                    .venv/bin/python -m pip install \
                        -r requirements.txt \
                        pytest-cov
                '''
            }
        }

        stage('Run Tests and Coverage') {
            steps {
                sh '''
                    .venv/bin/python -m pytest \
                        --cov=app \
                        --cov-report=xml:coverage.xml

                    test -s coverage.xml

                    echo "Coverage report generated successfully."
                '''
            }
        }

        stage('SonarQube Analysis') {
            steps {
                script {
                    def scannerHome = tool 'mySonar'

                    withSonarQubeEnv('MySonar') {
                        sh """
                            ${scannerHome}/bin/sonar-scanner \
                            -Dsonar.projectKey=sonarqube-basic-project \
                            -Dsonar.projectName="Python Basic Project" \
                            -Dsonar.projectVersion=1.0 \
                            -Dsonar.sources=. \
                            -Dsonar.tests=. \
                            -Dsonar.test.inclusions=**/test_*.py \
                            -Dsonar.python.coverage.reportPaths=coverage.xml \
                            -Dsonar.python.version=3.9 \
                            -Dsonar.sourceEncoding=UTF-8 \
                            -Dsonar.exclusions=**/__pycache__/**,**/.pytest_cache/**,**/.venv/**,**/venv/**,**/coverage.xml
                        """
                    }
                }
            }
        }
    }

    post {
        always {
            echo 'Pipeline execution completed.'
        }

        success {
            echo 'SonarQube analysis submitted successfully!'
        }

        failure {
            echo 'Pipeline failed. Check Console Output for details.'
        }
    }
}
