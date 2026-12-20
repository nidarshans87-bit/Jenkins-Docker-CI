pipeline {
    agent any

    stages {
        stage('Check Docker') {
            steps {
                sh 'docker version'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t jenkins-docker-ci .'
            }
        }

        stage('Run Python Application') {
            steps {
                sh 'docker run --rm jenkins-docker-ci'
            }
        }
    }

    post {
        success {
            echo 'Docker CI Pipeline Successful!'
        }

        failure {
            echo 'Docker CI Pipeline Failed!'
        }
    }
}
