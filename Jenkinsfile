pipeline {
    agent any

    environment {
        APP_NAME = 'nutech-ecommerce'
        // Ubah ke 'true' nanti kalau mau ngetes skenario gagal + rollback otomatis
        SIMULATE_PROD_FAIL = 'false'
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Stage 1: Mengambil kode terbaru dari GitHub...'
                checkout scm
            }
            post {
                failure {
                    echo 'GAGAL di stage Checkout!'
                }
            }
        }

        stage('Build') {
            steps {
                echo 'Stage 2 (DUMMY): Install dependensi dan build aplikasi...'
            }
            post {
                failure {
                    echo 'GAGAL di stage Build!'
                }
            }
        }

        stage('Unit Test') {
            steps {
                echo 'Stage 3 (DUMMY): Menjalankan unit test (nanti wajib coverage >= 70%)...'
            }
            post {
                failure {
                    echo 'GAGAL di stage Unit Test!'
                }
            }
        }

        stage('SAST SonarQube') {
            steps {
                echo 'Stage 4 (DUMMY): Scanning keamanan kode via SonarQube...'
            }
            post {
                failure {
                    echo 'GAGAL di stage SAST SonarQube!'
                }
            }
        }

        stage('Archive Artifact') {
            steps {
                echo 'Stage 5 (DUMMY): Menyimpan artifact hasil build...'
                sh 'echo "dummy-build-$BUILD_NUMBER" > build-info.txt'
                archiveArtifacts artifacts: 'build-info.txt', fingerprint: true
            }
            post {
                failure {
                    echo 'GAGAL di stage Archive Artifact!'
                }
            }
        }

        stage('Deploy Staging') {
            steps {
                echo 'Stage 6 (DUMMY): Menjalankan Ansible deploy.yml ke staging...'
            }
            post {
                failure {
                    echo 'GAGAL di stage Deploy Staging!'
                }
            }
        }

        stage('Health Check Staging') {
            steps {
                echo 'Stage 7 (DUMMY): Cek /health staging (nanti 3x coba jeda 30 detik)...'
            }
            post {
                failure {
                    echo 'GAGAL di stage Health Check Staging!'
                }
            }
        }

        stage('Production Approval Gate') {
            input {
                message 'Staging aman. Setuju lanjut deploy ke Production?'
                ok 'Lanjut Deploy'
            }
            steps {
                echo 'Disetujui! Melanjutkan ke deployment Production...'
            }
            post {
                failure {
                    echo 'Production Gate ditolak atau gagal!'
                }
            }
        }

        stage('Deploy & Health Check Production') {
            steps {
                catchError(buildResult: 'FAILURE', stageResult: 'FAILURE') {
                    script {
                        if (env.SIMULATE_PROD_FAIL == 'true') {
                            env.NEED_ROLLBACK = 'true'
                            error('Simulasi gagal deploy/health check Production!')
                        }
                        echo 'Stage 9 (DUMMY): Deploy Production berhasil & /health HTTP 200!'
                    }
                }
            }
            post {
                failure {
                    echo 'GAGAL di Production! Memicu stage Rollback...'
                }
            }
        }

        stage('Rollback Production') {
            when {
                expression { return env.NEED_ROLLBACK == 'true' }
            }
            steps {
                echo 'Stage 10 (DUMMY): Rollback otomatis ke versi sebelumnya!'
            }
            post {
                failure {
                    echo 'GAGAL di stage Rollback!'
                }
            }
        }
    }

    post {
        success {
            withCredentials([string(credentialsId: 'discord-webhook', variable: 'DISCORD_URL')]) {
                sh '''
                    STATUS=$(curl -sS -o /dev/null -w "%{http_code}" -H "Content-Type: application/json" -X POST -d '{"content":"✅ **BUILD BERHASIL** | Job: '"$JOB_NAME"' | Build #'"$BUILD_NUMBER"' | Branch: '"${GIT_BRANCH:-unknown}"'"}' "$DISCORD_URL")
                    echo "Discord HTTP Status: $STATUS"
                '''
            }
        }
        failure {
            withCredentials([string(credentialsId: 'discord-webhook', variable: 'DISCORD_URL')]) {
                sh '''
                    STATUS=$(curl -sS -o /dev/null -w "%{http_code}" -H "Content-Type: application/json" -X POST -d '{"content":"❌ **BUILD GAGAL** | Job: '"$JOB_NAME"' | Build #'"$BUILD_NUMBER"' | Branch: '"${GIT_BRANCH:-unknown}"'"}' "$DISCORD_URL")
                    echo "Discord HTTP Status: $STATUS"
                '''
            }
        }
    }
}