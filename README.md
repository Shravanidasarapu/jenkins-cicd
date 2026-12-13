Jenkins CI/CD Pipeline Using Docker

Project Overview

This project demonstrates how to create a simple CI/CD pipeline using Jenkins and Docker. The pipeline automates the build, test, and deployment process of a web application.

Objectives

- Create a simple web application.
- Build a Docker image using a Dockerfile.
- Configure a Jenkins pipeline using a Jenkinsfile.
- Automate Build, Test, and Deploy stages.
- Run the application inside a Docker container.

Technologies Used

- Jenkins
- Docker
- Git and GitHub
- HTML
- Nginx
- VS Code

Project Structure

jenkins-cicd/
├── app/
│   └── index.html
├── Screenshots/
├── Dockerfile
├── Jenkinsfile
└── README.md

CI/CD Pipeline Stages

1. Build: Builds the Docker image.
2. Test: Checks the application.
3. Deploy: Runs the application in a Docker container.
4. Post Actions: Displays pipeline completion status.

Docker Commands

Build Docker Image

docker build -t jenkins-cicd:v1 .

Run Docker Container

docker run -d -p 8082:80 --name jenkins-cicd jenkins-cicd:v1

Check Running Containers

docker ps

Application Output

Open the following URL in your browser:

http://localhost:8082

Expected Output:

Hello! Jenkins CI/CD Pipeline

My first Jenkins deployment is successful.

Project Screenshots

Screenshots of the GitHub repository, Docker image, Docker container, Jenkins pipeline stages, successful pipeline execution, and application output are available in the "Screenshots" folder.

Project Outcome

Successfully created a Jenkins CI/CD pipeline integrated with Docker to automate the build, test, and deployment process of a web application.

Author

Shravani Dasarapu




