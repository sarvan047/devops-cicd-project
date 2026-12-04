pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'saravanarajaws/devops-cicd-web'
        DOCKER_CREDENTIALS = 'dockerhub-creds'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t devops-cicd-web .'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker tag devops-cicd-web:latest $DOCKER_IMAGE:latest
                        docker push $DOCKER_IMAGE:latest
                        docker logout
                    '''
                }
            }
        }

        stage('Deploy Container') {
            steps {
                sh '''
                    docker pull $DOCKER_IMAGE:latest
                    docker rm -f jenkins-deploy-container || true
                    docker run -d --name jenkins-deploy-container -p 8083:80 $DOCKER_IMAGE:latest
                    docker ps
                '''
            }
        }
    }
}
