pipeline {
    agent any

    tools {
        nodejs 'Node 7.8.0'
    }

    environment {
        // Определяем порт в зависимости от ветки
        APP_PORT = "${env.BRANCH_NAME == 'main' ? '3000' : '3001'}"
    }

    stages {
        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }
        stage('Build Docker Image') {
            steps {
                sh "docker build -t my-app:${env.BRANCH_NAME} ."
            }
        }
        stage('Deploy') {
            steps {
                // Останавливаем старый контейнер, если он есть, и запускаем новый
                sh "docker stop my-app-${env.BRANCH_NAME} || true"
                sh "docker rm my-app-${env.BRANCH_NAME} || true"
                sh "docker run -d --name my-app-${env.BRANCH_NAME} -p ${APP_PORT}:3000 my-app:${env.BRANCH_NAME}"
            }
        }
    }
}
