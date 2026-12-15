
pipeline {
    agent any

    stages {

        stage('Git Checkout') {
            steps {
                git branch: 'main',
                url: 'https://github.com/Uday-63/Flipkart-Management-System.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t flipkart-app:latest .'
            }
        }

        stage('Docker Deploy') {
            steps {
                sh '''
                    docker stop flipkart-container || true
                    docker rm flipkart-container || true

                    docker run -d \
                    --name flipkart-container \
                    -p 8081:8080 \
                    flipkart-app:latest
                '''
            }
        }

        stage('Verify') {
            steps {
                sh 'docker ps'
            }
        }
    }

    post {
        success {
            echo 'Application deployed successfully!'
        }

        failure {
            echo 'Deployment failed. Check console output.'
        }
    }
}
