
pipeline {
    agent any

    tools {
        jdk 'JDK25'
        maven 'Maven3.10'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/vvce24cseaiml0094-collab/mavenproject/new/main'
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
    }

    post {
        success {
            echo 'Maven Build Successful!'
        }
        failure {
            echo 'Maven Build Failed!'
        }
    }
}
