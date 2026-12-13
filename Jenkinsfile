
pipeline {
    agent any

    tools {
        jdk 'JDK25'
        maven 'Maven3.10'
    }

    environment {
        DOCKER_USER = 'm308'
        IMAGE_NAME = 'basic-maven-project'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                bat 'mvn clean compile'
            }
        }

        stage('Test') {
            steps {
                bat 'mvn test'
            }
        }

        stage('Package') {
            steps {
                bat 'mvn clean package'
            }
        }

        stage('Docker Build') {
            steps {
                bat 'docker build -t %DOCKER_USER%/%IMAGE_NAME%:latest .'
            }
        }

        stage('Docker Login and Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USERNAME',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {
                    bat '''
                    echo %DOCKER_PASSWORD% | docker login -u %DOCKER_USERNAME% --password-stdin
                    docker push %DOCKER_USER%/%IMAGE_NAME%:latest
                    docker logout
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Maven Build and Docker Push Successful!'
        }
        failure {
            echo 'Pipeline Failed!'
        }
    }
}
