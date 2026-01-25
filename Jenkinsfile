pipeline{
    agent any
    
    stages{
        stage("Login to Docker CLI"){
            steps{
                echo "Version of Docker"
                sh 'docker --version'
                echo "Logging into Docker Hub"
                withCredentials([usernamePassword(credentialsId: 'DockerCreds', passwordVariable: 'passwd', usernameVariable: 'uname')]) {
                }
            }
        }
        stage("Dockerize the webapp"){
            steps{
                echo "-------------------------Building Docker Image--------------------------------"
                sh 'docker build -t abhinallana/webapp:v0 .'
                echo "-------------------------Running Docker Container--------------------------------"
                sh 'docker run -d -p 8008:80 --name webapp_container abhinallana/webapp:v0'
            }
        }
    }
}