pipeline {
    agent any

    environment {
        IMAGE_NAME = "simple-webapp"
    }

    stages {
        stage('Build Docker Image') {
            steps {
                bat 'docker build -t %IMAGE_NAME%:%BUILD_NUMBER% .'
            }
        }

        stage('Run Container') {
            steps {
                bat '''
                docker stop simple-webapp || exit 0
                docker rm simple-webapp || exit 0
                docker run -d --name simple-webapp -p 8080:80 %IMAGE_NAME%:%BUILD_NUMBER%
                '''
            }
        }
    }
}
