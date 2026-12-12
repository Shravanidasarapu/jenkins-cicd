pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo 'Building Docker image...'
                sh 'docker build -t jenkins-cicd:v1 .'
            }
        }
        stage('Test') {
            steps {
                echo 'Testing the application...'
                sh 'docker run --rm jenkins-cicd:v1 sh -c "test -f /usr/share/nginx/html/index.html"'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying the application...'
                sh 'docker rm -f jenkins-app || true'
                sh 'docker run -d -p 8081:80 --name jenkins-app jenkins-cicd:v1'
            }
        }
    }
    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
        }
        failure {
            echo 'CI/CD Pipeline failed!'
        }
    }
}
