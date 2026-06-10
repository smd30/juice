pipeline {
    agent any

    triggers {
        githubPush()
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Snyk IaC Scan') {
            steps {
                sh '''
                    snyk auth $SNYK_TOKEN
                    snyk iac test . --json > snyk-iac-report.json
                '''
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('Lancer Juice Shop') {
            steps {
                sh '''
                    nohup npm start &
                    sleep 20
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
                archiveArtifacts artifacts: 'zap_rapport.html, snyk-iac-report.json', fingerprint: true
            }
        }
    }

    post {
        always {
            emailext (
                subject: "Pipeline DevSecOps #${BUILD_NUMBER} - ${currentBuild.currentResult}",
                body: "Build terminé. ZAP + Snyk exécutés. Voir Jenkins : ${BUILD_URL}",
                to: 'diopsokhnambaye15@gmail.com',
                attachmentsPattern: 'zap_rapport.html, snyk-iac-report.json'
            )
        }
    }
}