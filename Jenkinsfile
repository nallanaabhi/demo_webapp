pipeline{
    agent any
    
    stages{
        stage("Login to Docker CLI"){
            steps{
                echo "Version of Docker"
                sh 'docker --version'
                echo "Logging into Docker Hub"
                withCredentials([usernamePassword(credentialsId: 'Dockercreds', passwordVariable: 'passwd', usernameVariable: 'uname')]) {
                }
            }
        }
        stage("Dockerize the webapp"){
            steps{
                echo "-------------------------Building Docker Image--------------------------------"
                sh 'docker build -t abhinallana/webapp:v0 .'
                echo "-------------------------Running Docker Container--------------------------------"
                sh 'docker rm -f webapp_container' //removing the existing container if any
                sh 'docker run -d -p 8008:80 --name webapp_container abhinallana/webapp:v0'
            }
        }
        stage("Push Docker image to ECR"){
            steps{
                sh 'docker tag abhinallana/webapp:v0 982911664046.dkr.ecr.us-east-1.amazonaws.com/demoapps/webapp:v0'
                echo "------------------------Configuring AWS CLI------------------------------"

                withCredentials([aws(accessKeyVariable: 'AWS_ACCESS_KEY_ID', credentialsId: 'AWS_Credentials', secretKeyVariable: 'AWS_SECRET_ACCESS_KEY')]) {
                    sh 'aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 982911664046.dkr.ecr.us-east-1.amazonaws.com'
                }
                
                sh 'docker push 982911664046.dkr.ecr.us-east-1.amazonaws.com/demoapps/webapp:v0'
            }
        }
    }
}