pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "<your-dockerhub-username>/devops-app"
    }

    stages {

        stage('Checkout') {
            steps {
                git 'https://github.com/<your-username>/DevOps-Pipeline.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'pip3 install -r app/requirements.txt'
            }
        }

        stage('Test') {
            steps {
                sh 'echo "Running tests..."'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $DOCKER_IMAGE:latest .'
            }
        }

        stage('Push Image') {
            steps {
                sh 'docker push $DOCKER_IMAGE:latest'
            }
        }
    }
}
