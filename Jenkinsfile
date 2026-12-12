pipeline {
    agent any
    environment {
        PATH = "C:\\Users\\MEGHANA\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin;${env.PATH}"
    }
    stages {
        stage('Build') {
            steps {
                echo 'Building Docker image...'
                bat 'docker build -t jenkins-cicd:v1 .'
            }
        }
        stage('Test') {
            steps {
                echo 'Testing the application...'
                bat 'docker run --rm jenkins-cicd:v1 ls /usr/share/nginx/html/index.html'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying the application...'
                bat 'docker rm -f jenkins-app || exit 0'
                bat 'docker run -d -p 8081:80 --name jenkins-app jenkins-cicd:v1'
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
