pipeline {
    agent any

    environment {
        APP_NAME = 'nadi-app'
        VENV_DIR = '.venv'
        SONAR_PROJECT_KEY = 'nadi-devsecops'
    }

    stages {
        stage('1. Checkout') {
            steps {
                checkout scm
            }
            post {
                failure {
                    echo 'ERROR: Stage Checkout gagal. Cek akses repository atau branch.'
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
                    pytest --cov=app --cov-report=xml --cov-report=term --cov-fail-under=70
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
                archiveArtifacts artifacts: 'app/**, docker/**, compose.yaml, coverage.xml', fingerprint: true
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
            echo "Pipeline CI BERHASIL untuk ${env.JOB_NAME} #${env.BUILD_NUMBER}"
        }
        failure {
            echo "Pipeline CI GAGAL untuk ${env.JOB_NAME} #${env.BUILD_NUMBER}"
        }
    }
}