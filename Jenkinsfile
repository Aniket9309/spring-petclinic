pipeline {
  agent any
  environment {
    AWS_REGION = 'ap-south-1'
    ACCOUNT_ID = '357467906493'
    ECR_URI    = "${ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/petclinic"
    IMAGE_TAG  = "${env.BUILD_NUMBER}"
    CLUSTER    = 'petclinic-eks'
  }
  stages {
    stage('Checkout') {
      steps { checkout scm }
    }

    stage('Build & Test') {
      steps { sh './mvnw -B clean verify' }
    }

    stage('Trivy FS Scan') {
      steps { sh 'trivy fs --severity HIGH,CRITICAL --exit-code 0 .' }
    }

    stage('Docker Build') {
      steps { sh 'docker build -t $ECR_URI:$IMAGE_TAG .' }
    }

    stage('Trivy Image Scan') {
      steps { sh 'trivy image --severity CRITICAL --exit-code 0 $ECR_URI:$IMAGE_TAG' }
    }

    stage('Push to ECR') {
      steps {
        sh '''
          aws ecr get-login-password --region $AWS_REGION | docker login --username AWS --password-stdin $ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com
          docker push $ECR_URI:$IMAGE_TAG
        '''
      }
    }

    stage('Deploy to EKS') {
      steps {
        sh '''
          aws eks update-kubeconfig --name $CLUSTER --region $AWS_REGION
          sed "s|IMAGE_PLACEHOLDER|$ECR_URI:$IMAGE_TAG|" k8s/deployment.yaml | kubectl apply -f -
          kubectl rollout status deployment/petclinic -n petclinic --timeout=300s
        '''
      }
    }
  }
  post {
    failure { echo 'Pipeline failed, check logs' }
    always  { sh 'docker image prune -f' }
  }
}
