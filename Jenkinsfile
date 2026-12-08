pipeline{
    agent any

    stages{
        stage('build docker image'){
            steps{
                bat 'docker build -t flask-jenkins1:v1 .'
                }
        }

    }
}