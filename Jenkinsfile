
pipeline {
    agent any

    
    
    stages {
        stage('Check Maven') {
            steps {
                bat 'mvn -version'
            }
        }
        stage('Checkout') {
            steps {
                echo 'Repository checked out by Jenkins'
            }
        }

        stage('Build') {
            steps {
                echo 'Preparing to build Spring Boot application'
            }
        }

        stage('Test') {
            steps {
                echo 'Preparing to run tests'
            }
        }
    }
}
