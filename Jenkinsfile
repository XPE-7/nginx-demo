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
                sh 'docker tag nginx-demo richang9125/nginx-demo'
            }
        }

        stage('Push') {
            steps {
                sh 'docker login -u richang9125 -p Omh@00108'
                sh 'docker push richang9125/nginx-demo'
            }
        }

        stage('Deploy') {
            steps {
                sh 'kubectl apply -f deployment.yaml'
            }
        }
    }
}
