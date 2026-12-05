
pipeline {
    agent {
        docker {
            image 'maven:3.9-eclipse-temurin-21'
            args '--network jenkins-network'
        }
    }

    environment {
        DB_URL = 'jdbc:postgresql://code-review-db:5432/code_review_db'
        DB_USERNAME = 'postgres'
        DB_PASSWORD = 'postgres'
    }
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build and Test') {
            steps {
                sh '''
                    mvn --batch-mode clean package \
                    -Dmaven.test.skip=true \
                    "-Ddb.url=$DB_URL" \
                    "-Ddb.user=$DB_USERNAME" \
                    "-Ddb.password=$DB_PASSWORD"
                '''
            }
        }

        stage('Verify JAR') {
            steps {
                sh 'find . -name "*.jar" -type f'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t code-review:latest .'
            }
        }
    }
}
