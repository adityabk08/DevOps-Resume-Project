
pipeline {
    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t aditya-resume:latest .'
            }
        }

        stage('Deploy Website') {
            steps {
                bat '''
                docker rm -f aditya-resume 2>NUL
                docker run -d --name aditya-resume -p 8085:80 aditya-resume:latest
                '''
            }
        }
    }

    post {
        success {
            slackSend(
                channel: '#devops-project',
                message: 'SUCCESS: Resume website deployed successfully!'
            )
        }

        failure {
            slackSend(
                channel: '#devops-project',
                message: 'FAILED: Resume website deployment failed!'
            )
        }
    }
}
