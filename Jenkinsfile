pipeline {
    agent {
        docker {
            image 'maven:3.9-eclipse-temurin-21'
            args '-v jenkins_maven_repo:/root/.m2'
        }
    }

    stages {
        stage('Check Environment') {
            steps {
                sh 'mvn -version'
                sh 'java -version'
            }
        }

        stage('Checkout') {
            steps {
                echo 'Source code is available in the workspace'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }
    }
}
