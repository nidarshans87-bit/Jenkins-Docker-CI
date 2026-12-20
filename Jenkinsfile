
pipeline {
    agent any

    stages {
        stage('Check Environment') {
            steps {
                sh 'pwd'
                sh 'ls -la'
            }
        }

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

        stage('Run Docker Container') {
            steps {
                sh '''
                    docker rm -f jenkins-docker-ci || true
                    docker run -d \
                        --name jenkins-docker-ci \
                        -p 5000:5000 \
                        jenkins-docker-ci
                '''
            }
        }

        stage('Verify Container') {
            steps {
                sh 'docker ps'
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
