pipeline {
    agent any

    parameters {
        booleanParam(
            name: 'SIMULATE_PROD_FAILURE',
            defaultValue: false,
            description: 'Centang untuk simulasi gagal Health Check Production (demo Automatic Rollback)'
        )
    }

    environment {
        APP_NAME                  = 'nadi-app'
        VENV_DIR                  = '.venv'
        SONAR_PROJECT_KEY         = 'nadi-devsecops'
        STAGING_HEALTH            = 'http://nadi-staging-app:5000/health'
        PROD_HEALTH               = 'http://nadi-prod-app:5000/health'
        IMAGE_TAG                 = "${env.BUILD_NUMBER}"
        ANSIBLE_HOST_KEY_CHECKING = 'False'
        DEPLOY_PROD_FAILED        = 'false'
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

        stage('5. Archive Artifact & Build Image') {
            steps {
                archiveArtifacts artifacts: 'app/**, docker/**, docker-compose.yml, coverage.xml', fingerprint: true
                sh "docker build --target runtime -t ${APP_NAME}:${IMAGE_TAG} -f docker/Dockerfile ."
            }
            post {
                failure {
                    echo 'ERROR: Stage Archive Artifact atau Build Image gagal.'
                }
            }
        }

        stage('6. Deploy Staging') {
            steps {
                withCredentials([
                    file(credentialsId: 'ansible-vault-pass', variable: 'VAULT_PASS'),
                    file(credentialsId: 'ansible-ssh-key', variable: 'SSH_KEY')
                ]) {
                    sh '''
                        KEY_FILE="/tmp/ansible_key_$$"
                        VAULT_FILE="/tmp/vault_pass_$$"
                        trap 'rm -f "${KEY_FILE}" "${VAULT_FILE}"' EXIT
                        cp "${SSH_KEY}" "${KEY_FILE}" && chmod 600 "${KEY_FILE}"
                        cp "${VAULT_PASS}" "${VAULT_FILE}" && chmod 600 "${VAULT_FILE}"

                        ansible-playbook ansible/deploy.yml \
                          -i ansible/inventory/staging \
                          --private-key "${KEY_FILE}" \
                          --vault-password-file "${VAULT_FILE}" \
                          -e "app_version=${IMAGE_TAG} health_url=${STAGING_HEALTH}"
                    '''
                }
            }
            post {
                failure {
                    echo 'ERROR: Stage Deploy Staging via Ansible gagal.'
                }
            }
        }

        stage('7. Health Check Staging') {
            steps {
                sh '''
                    for i in 1 2 3; do
                        CODE=$(curl -s -o /dev/null -w "%{http_code}" "${STAGING_HEALTH}" || echo "000")
                        echo "Staging Health Check ${i}/3 -> HTTP ${CODE}"
                        if [ "${CODE}" = "200" ]; then
                            echo "Staging HEALTHY (HTTP 200)"
                            exit 0
                        fi
                        if [ "${i}" -lt 3 ]; then sleep 30; fi
                    done
                    echo "ERROR: Staging tidak mengembalikan HTTP 200 setelah 3x percobaan."
                    exit 1
                '''
            }
            post {
                failure {
                    echo 'ERROR: Stage Health Check Staging gagal.'
                }
            }
        }

        stage('8. Production Gate') {
            steps {
                timeout(time: 30, unit: 'MINUTES') {
                    input message: "Deploy ${APP_NAME}:${IMAGE_TAG} ke PRODUCTION?",
                          ok: 'Approve & Deploy Production',
                          submitterParameter: 'APPROVER'
                }
            }
            post {
                failure {
                    echo 'ERROR: Production Gate ditolak atau timeout.'
                }
            }
        }

        stage('9. Deploy Production') {
            steps {
                script {
                    def prevImage = sh(
                        script: "docker inspect --format '{{.Config.Image}}' nadi-prod-app 2>/dev/null || echo 'none'",
                        returnStdout: true
                    ).trim()
                    env.PREV_IMAGE = prevImage
                    echo "Versi production sebelumnya: ${env.PREV_IMAGE}"

                    def prodCheckUrl = params.SIMULATE_PROD_FAILURE
                        ? 'http://nadi-prod-app:5000/health-simulasi-gagal'
                        : env.PROD_HEALTH

                    try {
                        withCredentials([
                            file(credentialsId: 'ansible-vault-pass', variable: 'VAULT_PASS'),
                            file(credentialsId: 'ansible-ssh-key', variable: 'SSH_KEY')
                        ]) {
                            sh """
                                KEY_FILE="/tmp/ansible_key_\$\$"
                                VAULT_FILE="/tmp/vault_pass_\$\$"
                                trap 'rm -f "\${KEY_FILE}" "\${VAULT_FILE}"' EXIT
                                cp "\${SSH_KEY}" "\${KEY_FILE}" && chmod 600 "\${KEY_FILE}"
                                cp "\${VAULT_PASS}" "\${VAULT_FILE}" && chmod 600 "\${VAULT_FILE}"

                                ansible-playbook ansible/deploy.yml \
                                  -i ansible/inventory/production \
                                  --private-key "\${KEY_FILE}" \
                                  --vault-password-file "\${VAULT_FILE}" \
                                  -e "app_version=${IMAGE_TAG} health_url=${env.PROD_HEALTH}"

                                for i in 1 2 3; do
                                    CODE=\$(curl -s -o /dev/null -w "%{http_code}" "${prodCheckUrl}" || echo "000")
                                    echo "Prod Health Check \${i}/3 -> HTTP \${CODE} (${prodCheckUrl})"
                                    if [ "\${CODE}" = "200" ]; then
                                        echo "Production HEALTHY (HTTP 200)"
                                        docker tag ${APP_NAME}:${IMAGE_TAG} ${APP_NAME}:prod
                                        exit 0
                                    fi
                                    if [ "\${i}" -lt 3 ]; then sleep 30; fi
                                done
                                echo "ERROR: Production tidak mengembalikan HTTP 200 setelah 3x percobaan."
                                exit 1
                            """
                        }
                    } catch (err) {
                        echo "PERINGATAN: Deploy/Health Check Production gagal! Menyiapkan Stage Rollback..."
                        env.DEPLOY_PROD_FAILED = 'true'
                        env.PROD_ERROR = err.message
                    }
                }
            }
            post {
                failure {
                    echo 'ERROR: Stage Deploy Production gagal.'
                }
            }
        }

        stage('10. Rollback Production') {
            when {
                expression { env.DEPLOY_PROD_FAILED == 'true' }
            }
            steps {
                script {
                    if (env.PREV_IMAGE != 'none' && env.PREV_IMAGE.contains(':')) {
                        def prevTag = env.PREV_IMAGE.split(':')[-1]
                        echo "Memulai Automatic Rollback ke ${env.PREV_IMAGE} (tag: ${prevTag})..."
                        withCredentials([
                            file(credentialsId: 'ansible-vault-pass', variable: 'VAULT_PASS'),
                            file(credentialsId: 'ansible-ssh-key', variable: 'SSH_KEY')
                        ]) {
                            sh """
                                KEY_FILE="/tmp/ansible_key_\$\$"
                                VAULT_FILE="/tmp/vault_pass_\$\$"
                                trap 'rm -f "\${KEY_FILE}" "\${VAULT_FILE}"' EXIT
                                cp "\${SSH_KEY}" "\${KEY_FILE}" && chmod 600 "\${KEY_FILE}"
                                cp "\${VAULT_PASS}" "\${VAULT_FILE}" && chmod 600 "\${VAULT_FILE}"

                                ansible-playbook ansible/deploy.yml \
                                  -i ansible/inventory/production \
                                  --private-key "\${KEY_FILE}" \
                                  --vault-password-file "\${VAULT_FILE}" \
                                  -e "app_version=${prevTag} health_url=${env.PROD_HEALTH}"
                            """
                        }
                        echo "ROLLBACK BERHASIL ke versi ${env.PREV_IMAGE}."
                    } else {
                        echo "Tidak ada versi production sebelumnya untuk di-rollback."
                    }
                    error("Deployment production gagal dan rollback telah dijalankan: ${env.PROD_ERROR}")
                }
            }
            post {
                failure {
                    echo 'ERROR: Pipeline GAGAL karena Deploy Production tidak lolos — Automatic Rollback dieksekusi.'
                }
            }
        }
    }

    post {
        success {
            withCredentials([string(credentialsId: 'discord-webhook-url', variable: 'DISCORD_URL')]) {
                sh '''
                    curl -fsS -H "Content-Type: application/json" \
                      -d "{\\"content\\": \\"[SUCCESS] Pipeline CI/CD ${JOB_NAME} #${BUILD_NUMBER} BERHASIL sampai PRODUCTION\\"}" \
                      "${DISCORD_URL}"
                '''
            }
        }
        failure {
            withCredentials([string(credentialsId: 'discord-webhook-url', variable: 'DISCORD_URL')]) {
                sh '''
                    curl -fsS -H "Content-Type: application/json" \
                      -d "{\\"content\\": \\"[FAILED] Pipeline CI/CD ${JOB_NAME} #${BUILD_NUMBER} GAGAL (cek Stage 10 Rollback & console output)\\"}" \
                      "${DISCORD_URL}"
                '''
            }
        }
    }
}
