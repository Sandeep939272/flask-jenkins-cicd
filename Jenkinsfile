pipeline{
    agent any

    stages{
        stage('build docker image'){
            steps{
                bat 'docker build -t flask-jenkins2:v1 .'
                }
        }

    }
}
