pipeline {

    agent any

    environment {

        AWS_REGION = 'us-east-1'

        ECR_REPO = '158648291607.dkr.ecr.us-east-1.amazonaws.com/backend-app'

        IMAGE_TAG = 'latest'

    }

    stages {

        stage('Checkout Code') {

            steps {

                checkout scm

            }

        }

        stage('Build Docker Image') {

            steps {

                sh 'docker build -t backend-app .'

            }

        }

        stage('Tag Image') {

            steps {

                sh 'docker tag backend-app:latest $ECR_REPO:$IMAGE_TAG'

            }

        }

        stage('Login to ECR') {

            steps {

                sh '''

                aws ecr get-login-password --region $AWS_REGION | \

                docker login --username AWS --password-stdin $ECR_REPO

                '''

            }

        }

        stage('Push to ECR') {

            steps {

                sh 'docker push $ECR_REPO:$IMAGE_TAG'

            }

        }

        stage('Deploy Container') {

            steps {

                sh '''

                docker stop backend-container || true

                docker rm backend-container || true

                docker run -d -p 3000:3000 \

                --name backend-container \

                $ECR_REPO:$IMAGE_TAG

                '''

            }

        }

    }

}
 
