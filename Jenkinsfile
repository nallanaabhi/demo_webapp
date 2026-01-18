pipeline{
    agent any
    
    stages{
        stage("Git Initialisation"){
            steps{
                sh 'git clone https://github.com/nallanaabhi/demo_webapp.git'
            }
        }
        stage("Dockerize the webapp"){
            steps{
                sh 'docker --version'
                sh 'usermod -aG docker $USER'
                sh 'docker build -t abhinallana/webapp:v1 .'
            }
        }
    }
}