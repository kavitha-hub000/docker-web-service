pipeline{
  agent any

  stages{
    stage('Checkout'){
      steps{
        checkout scm
      }
    }
    
    stage('Build Docker Image'){
      steps{
        bat'docker build -t web-service:v1 .'
      }
    }

    stage('Run Docker Container'){
      steps{
        bat'docker rm -f web-service || exit O'
        bat'docker run -d -p 5000:5000 --name web-service web-service:v1'
      }
     }
    }
   }