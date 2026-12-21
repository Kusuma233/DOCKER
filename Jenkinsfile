pipeline{
  agent any
  environment{
    REGISTRY = "localhost:5000"
    IMAGE_NAME = "anil-demo-app"
    PYTHON = "C://Users//STUDENT//AppData//Local//Programs//Python//Python313//python.exe"
    DOCKER = "C://Program Files//Docker//Docker//resources//bin//docker.exe"
  }

  stages{
    stage('Checkout'){
      steps{
        checkout scm
      }
    }
    stage('Compile app.py'){
      steps{
        echo 'compiling app.py'
        bat 'C://Users//STUDENT//AppData//Local//Programs//Python//Python313//python.exe -m py_compile app.py'
      }
    }
    stage('Tagging and building'){
      steps{
        bat "\"${DOCKER}\" build -t ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} -t ${REGISTRY}/${IMAGE_NAME}:latest ."
      }
    }
    stage('Pushing the image'){
      steps{
        bat "\"${DOCKER}\" push ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
        bat "\"${DOCKER}\" push ${REGISTRY}/${IMAGE_NAME}:latest"
      }
    }
  }

  post{
    success{
      echo 'successful build'
    }
    failure{
      echo 'failed to build'
    }
  }
}
