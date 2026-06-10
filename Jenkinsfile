pipeline {
    agent any

    triggers {
        githubPush()
    }

    environment {
        SNYK_TOKEN = credentials('SNYK_TOKEN')
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Clean Workspace') {
            steps {
                deleteDir()
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                    npm ci || npm install --include=dev
                '''
            }
        }

        stage('Snyk IaC Scan') {
            steps {
                sh '''
                    snyk auth $SNYK_TOKEN
                    snyk iac test . --json > snyk-iac-report.json || true
                '''
            }
        }

        stage('Lancer Juice Shop') {
            steps {
                sh '''
                    nohup npm start > app.log 2>&1 &
                    sleep 25
                '''
            }
        }

        stage('Scan DAST avec ZAP') {
            steps {
                sh '''
                    zaproxy -cmd \
                        -quickurl http://localhost:3000 \
                        -quickprogress \
                        -quickout zap_rapport.html
                '''
            }
        }

        stage('Archiver les rapports') {
            steps {
                archiveArtifacts artifacts: 'zap_rapport.html, snyk-iac-report.json, app.log', fingerprint: true
            }
        }
    }

    post {
        always {
            emailext (
                subject: "Pipeline DevSecOps #${BUILD_NUMBER} - ${currentBuild.currentResult}",
                body: "Build terminé. Snyk + ZAP exécutés. Voir Jenkins : ${BUILD_URL}",
                to: 'diopsokhnambaye15@gmail.com',
                attachmentsPattern: 'zap_rapport.html, snyk-iac-report.json'
            )
        }
    }
}