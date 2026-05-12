pipeline {
    agent any

    environment {
        IMAGE_NAME = "springboot-app"
        CONTAINER_NAME = "springboot-container"
    }

    tools {
        maven 'maven'
        jdk 'jdk17'
    }

    stages {

        stage('Checkout Code') {
            steps {
                git branch: 'main',
                url: 'git@github.com:gurkiran333/spring-financialAPI.git'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Build Application') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                docker pull $IMAGE_NAME || true
                docker build --cache-from $IMAGE_NAME -t $IMAGE_NAME .
                '''
            }
        }

        stage('Stop Old Container') {
            steps {
                sh '''
                docker stop $CONTAINER_NAME || true
                docker rm $CONTAINER_NAME || true
                '''
                docker run -d \
                --name $CONTAINER_NAME \
                -p 8081:8080 \
                $IMAGE_NAME
            steps {
                sh '''
                docker run -d \
                --name $CONTAINER_NAME \
                -p 8081:8080 \
                $IMAGE_NAME
                '''
            }
        }

    }

    post {

        success {
            echo 'Application deployed successfully!'
        }

        failure {
            echo 'Pipeline failed!'
        }

    }
}