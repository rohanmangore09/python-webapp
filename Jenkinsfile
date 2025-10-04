pipeline {
    agent any

    stages {
        stage('Clone Repository') {
            steps {
                git 'https://github.com/rohanmangore09/python-webapp.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t python-webapp .'
            }
        }

        stage('Run Container') {
            steps {
                sh '''
                docker stop python-webapp || true
                docker rm python-webapp || true
                docker run -d -p 8080:5000 --name python-webapp python-webapp
                '''
            }
        }
    }
}
