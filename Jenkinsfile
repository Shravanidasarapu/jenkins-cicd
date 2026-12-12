pipeline {
    agent any

    environment {
        DOCKER = '"C:\\Users\\MEGHANA\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe"'
    }

    stages {
        stage('Build') {
            steps {
                echo 'Building Docker image...'
                bat '%DOCKER% build -t jenkins-cicd:v1 .'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing the application...'
                bat '%DOCKER% run --rm jenkins-cicd:v1 sh -c "test -f /usr/share/nginx/html/index.html"'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying the application...'
                bat '%DOCKER% rm -f jenkins-app || exit /b 0'
                bat '%DOCKER% run -d -p 8081:80 --name jenkins-app jenkins-cicd:v1'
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
