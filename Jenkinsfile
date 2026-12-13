
pipeline {
    agent any

    tools {
        jdk 'JDK25'
        maven 'Maven3.10'
    }

    stages {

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
