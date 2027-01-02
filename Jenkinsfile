
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Recuperation du projet API-Automation'
            }
        }

        stage('Install Bruno CLI') {
            steps {
                bat 'npm install -g @usebruno/cli'
            }
        }

        stage('Run API Tests') {
            steps {
                dir('Bruno-Collection') {
                    bat '"C:\\Users\\Admin\\AppData\\Roaming\\npm\\bru.cmd" run --env local --reporter-html results.html'
                }
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: 'Bruno-Collection/results.html', allowEmptyArchive: true
        }
    }
}
