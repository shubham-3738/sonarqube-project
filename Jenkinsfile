
pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    stages {

        stage('Check Environment') {
            steps {
                echo 'Checking Jenkins environment...'

                sh '''
                    echo "Python version:"
                    python3 --version

                    echo "Git version:"
                    git --version
                '''
            }
        }

        stage('Setup Python Environment') {
            steps {
                echo 'Creating Python virtual environment...'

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
                echo 'Running Python tests...'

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
                            -Dsonar.exclusions=**/__pycache__/**,**/.pytest_cache/**,**/venv/**,**/.venv/**,**/coverage.xml
                        """
                    }
                }
            }
        }
    }

    post {
        always {
            echo 'Jenkins pipeline execution completed.'
        }

        success {
            echo 'SUCCESS: SonarQube analysis submitted.'
        }

        failure {
            echo 'FAILURE: Check Jenkins Console Output.'
        }
    }
}
