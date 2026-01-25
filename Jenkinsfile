pipeline{
    agent any
    
    stages{
        stage("Login to Docker CLI"){
            steps{
                echo "Version of Docker"
                sh 'docker --version'
                echo "Logging into Docker Hub"
                withCredentials([usernamePassword(credentialsId: 'docker-creds', passwordVariable: 'passwd', usernameVariable: 'uname')]) {
                echo "--------------------Docker login success------------------------------------"
                sh 'sudo usermod -aG docker jenkins'
                
            }
            }

        }
        stage("Dockerize the webapp"){
            steps{
                echo "-------------------------Building Docker Image--------------------------------"
                sh 'docker build -t abhinallana/webapp:v0 .'
            }
        }
    }
}