pipeline{
    agent {
        docker {
            image 'docker:24.0.2'
            args  '-v /var/run/docker.sock:/var/run/docker.sock --group-add 988 -u 0'
        }
    }
    
    stages{
        stage("Login to Docker CLI"){
            steps{
                echo "Version of Docker"
                sh 'id; ls -l /var/run/docker.sock; docker --version'
                echo "Logging into Docker Hub"
                withCredentials([usernamePassword(credentialsId: 'docker-creds', passwordVariable: 'passwd', usernameVariable: 'uname')]) {
                    // ...existing code...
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