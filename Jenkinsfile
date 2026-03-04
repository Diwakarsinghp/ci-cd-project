pipeline {
    agent any

    environment {
        IMAGE_NAME = "diwakardockeracc/ci-cd-demo"
    }

    stages {

        stage('Clone Code') {
            steps {
                git 'https://github.com/Diwakarsinghp/ci-cd-project.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $IMAGE_NAME:latest .'
            }
        }

        stage('Login to DockerHub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'diwakardockeracc',
                    usernameVariable: 'USERNAME',
                    passwordVariable: 'PASSWORD')]) {

                    sh 'echo $PASSWORD | docker login -u $USERNAME --password-stdin'
                }
            }
        }

        stage('Push Image') {
            steps {
                sh 'docker push $IMAGE_NAME:latest'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                docker stop demo || true
                docker rm demo || true
                docker run -d -p 80:3000 --name demo $IMAGE_NAME:latest
                '''
            }
        }
    }
}