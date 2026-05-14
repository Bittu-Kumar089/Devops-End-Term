pipeline {
    agent any

    environment {
        IMAGE_NAME = "endterms"
    }

    stages {

        stage('Clone Code') {
            steps {
                git 'https://github.com/Bittu-Kumar089/Devops-End-Term'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t %IMAGE_NAME% .'
            }
        }

        stage('Run Container') {
            steps {
                bat 'docker stop mycontainer || exit 0'
                bat 'docker rm mycontainer || exit 0'
                bat 'docker run -d -p 5000:5000 --name mycontainer %IMAGE_NAME%'
            }
        }
    }
}