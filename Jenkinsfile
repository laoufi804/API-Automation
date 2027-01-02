pipeline {
    agent any
    parameters {
        choice(
            name: 'ENVIRONMENT',
            choices: ['local', 'env_test', 'pre_prod'],
            description: 'Choisir l environnement de test'
        )
    }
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
                    bat "\"C:\\Users\\Admin\\AppData\\Roaming\\npm\\bru.cmd\" run --env %ENVIRONMENT% --reporter-html results.html"
                }
            }
        }
    }

    post {
        always {
            echo 'Pipeline termine'
        }

        success {
            echo 'Tous les tests API sont passes !'
        }

        failure {
            echo 'Attention : certains tests ont echoue !'
        }
    }
}
