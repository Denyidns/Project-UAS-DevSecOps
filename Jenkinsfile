pipeline {
    agent any

    environment {
        APP_NAME          = 'nadi-app'
        VENV_DIR          = '.venv'
        SONAR_PROJECT_KEY = 'nadi-devsecops'
    }

    stages {
        stage('1. Checkout') {
            steps {
                checkout scm
            }
            post {
                failure {
                    echo 'ERROR: Stage Checkout gagal. Cek URL repository, branch, atau akses GitHub.'
                }
            }
        }

        stage('2. Build') {
            steps {
                sh '''
                    python3 -m venv ${VENV_DIR}
                    . ${VENV_DIR}/bin/activate
                    pip install --upgrade pip
                    pip install -r app/requirements.txt
                    pip install -r requirements-test.txt
                    python -m compileall app/
                '''
            }
            post {
                failure {
                    echo 'ERROR: Stage Build gagal. Periksa dependency atau syntax Python.'
                }
            }
        }

        stage('3. Unit Test') {
            steps {
                sh '''
                    . ${VENV_DIR}/bin/activate
                    python -m pytest --cov=app --cov-branch --cov-report=xml:coverage.xml --cov-report=term-missing --cov-fail-under=70
                '''
            }
            post {
                failure {
                    echo 'ERROR: Stage Unit Test gagal atau code coverage < 70%.'
                }
            }
        }

        stage('4. SAST - SonarQube') {
            steps {
                withSonarQubeEnv('SonarQubeServer') {
                    sh '''
                        sonar-scanner \
                          -Dsonar.projectKey=${SONAR_PROJECT_KEY} \
                          -Dsonar.sources=app \
                          -Dsonar.tests=tests \
                          -Dsonar.python.version=3.12,3.13 \
                          -Dsonar.python.coverage.reportPaths=coverage.xml
                    '''
                }
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
            post {
                failure {
                    echo 'ERROR: Stage SAST gagal. Quality Gate SonarQube tidak lulus.'
                }
            }
        }

        stage('5. Archive Artifact') {
            steps {
                archiveArtifacts artifacts: 'app/**, docker/**, docker-compose.yml, coverage.xml', fingerprint: true
            }
            post {
                failure {
                    echo 'ERROR: Stage Archive Artifact gagal.'
                }
            }
        }
    }

    post {
        success {
            withCredentials([string(credentialsId: 'discord-webhook-url', variable: 'DISCORD_URL')]) {
                sh '''
                    curl -fsS -H "Content-Type: application/json" \
                      -d "{\\"content\\": \\"[SUCCESS] Jenkins CI ${JOB_NAME} #${BUILD_NUMBER} BERHASIL\\"}" \
                      "${DISCORD_URL}"
                '''
            }
        }
        failure {
            withCredentials([string(credentialsId: 'discord-webhook-url', variable: 'DISCORD_URL')]) {
                sh '''
                    curl -fsS -H "Content-Type: application/json" \
                      -d "{\\"content\\": \\"[FAILED] Jenkins CI ${JOB_NAME} #${BUILD_NUMBER} GAGAL — cek console output Jenkins\\"}" \
                      "${DISCORD_URL}"
                '''
            }
        }
    }
}
