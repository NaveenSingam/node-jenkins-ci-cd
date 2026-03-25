pipeline {
    agent any

    environment {
        IMAGE_NAME = "jenkins-demo-app"
    }

    stages {

        stage('Clone Repository') {
            steps {
                git 'git remote add origin https://github.com/NaveenSingam/node-jenkins-ci-cd.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('Run Tests') {
            steps {
                sh 'npm test'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $IMAGE_NAME .'
            }
        }

        stage('Run Container') {
            steps {
                sh 'docker run -d -p 3000:3000 $IMAGE_NAME'
            }
        }
    }
}