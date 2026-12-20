pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/nidarshans87-bit/Jenkins-Docker-CI.git'
            }
        }

        stage('Check Python') {
            steps {
                bat 'C:\\Users\\nidar\\AppData\\Local\\Microsoft\\WindowsApps\\PythonSoftwareFoundation.Python.3.13_qbz5n2kfra8p0\\python.exe --version'
            }
        }

        stage('Check Docker') {
            steps {
                bat 'docker --version'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t jenkins-docker-ci .'
            }
        }

        stage('Run Docker Container') {
            steps {
                bat 'docker run -d --name jenkins-docker-ci -p 5000:5000 jenkins-docker-ci'
            }
        }
    }

    post {
        success {
            echo 'Pipeline executed successfully!'
        }

        failure {
            echo 'Pipeline execution failed!'
        }
    }
}
