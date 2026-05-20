pipeline {
    agent any

    tools {
        jdk 'JDK17'
        maven 'Maven3'
    }

    stages {

        stage('Clone Repository') {
            steps {
                git 'git@github.com:PrajwalNN/java-demo-app.git'
            }
        }

        stage('Build Maven Project') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t java-demo-app .'
            }
        }

        stage('Stop Old Container') {
            steps {
                sh 'docker stop java-demo-container || true'
                sh 'docker rm java-demo-container || true'
            }
        }

        stage('Run Docker Container') {
            steps {
                sh 'docker run -d -p 9090:8080 --name java-demo-container java-demo-app'
            }
        }
    }
}
