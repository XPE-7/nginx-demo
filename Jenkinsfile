pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                sh 'docker build -t nginx-demo .'
            }
        }

        stage('Tag') {
            steps {
                sh 'docker tag nginx-demo YOUR_DOCKERHUB_USERNAME/nginx-demo'
            }
        }

        stage('Push') {
            steps {
                sh 'docker login -u YOUR_DOCKERHUB_USERNAME -p YOUR_DOCKERHUB_PASSWORD'
                sh 'docker push YOUR_DOCKERHUB_USERNAME/nginx-demo'
            }
        }

        stage('Deploy') {
            steps {
                sh 'kubectl apply -f deployment.yaml'
            }
        }
    }
}
