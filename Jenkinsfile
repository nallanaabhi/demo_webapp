pipeline{
    agent any
    
    stages{
        // stage("Git Initialisation"){
        //     steps{
        //         sh 'git clone https://github.com/nallanaabhi/demo_webapp.git'
        //     }
        // }

        stage("Login to Docker CLI"){
            steps{
                echo "Version of Docker"
                sh 'docker --version'
                echo "Logging into Docker Hub"
                withCredentials([usernamePassword(credentialsId: 'docker-creds', passwordVariable: 'passwd', usernameVariable: 'uname')]) {
                echo "--------------------Docker login success------------------------------------"
            }
            }

        }
        stage("Dockerize the webapp"){
            steps{
                echo "Building Docker Image"
                sh 'sudo docker build -t abhinallana/webapp:v0 .'
            }
        }
    }
}