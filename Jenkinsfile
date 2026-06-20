pipeline {
    agent any
    stages {
        stage(checkout) {
            steps {
                checkout scm
            }
        }
        stage(build) {
            steps {
                sh 'docker build -t my-nginx-image .'
                
            }
        }
        stage(deploy) {
            steps {
            sh 'docker stop my-container || true'
            sh 'docker rm my-container || true'
            sh 'docker run -d -p 80:80 --name my-container my-nginx-image'
        }
    }
}