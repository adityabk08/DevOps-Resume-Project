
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
                bat '"C:\\Users\\adity\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" build -t aditya-resume:latest .'
            }
        }

        stage('Deploy Website') {
            steps {
                bat '''
                "C:\\Users\\adity\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" rm -f aditya-resume 2>NUL
                "C:\\Users\\adity\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" run -d --name aditya-resume -p 8085:80 aditya-resume:latest
                '''
            }
        }
    }

    post {
        success {
            slackSend(
                channel: '#helpp',
                message: 'SUCCESS: Resume website deployed successfully!',
                tokenCredentialId: 'bb1'
            )
        }

        failure {
            slackSend(
                channel: '#helpp',
                message: 'FAILED: Resume website deployment failed!',
                tokenCredentialId: 'bb1'
            )
        }
    }
}
