pipeline {
    agent any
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
