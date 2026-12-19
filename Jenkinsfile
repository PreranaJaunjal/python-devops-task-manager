
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Connecting to GitHub...'
                git branch: 'main',
                    url: 'https://github.com/PreranaJaunjal/python-devops-task-manager.git'
            }
        }

        stage('Verify Python') {
            steps {
                sh 'python3 --version'
                sh 'python3 -m pip --version'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'python3 -m venv venv'
                sh '. venv/bin/activate && pip install -r requirements.txt'
            }
        }

        stage('Run Tests') {
            steps {
                sh '. venv/bin/activate && python -m pytest -v'
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Task Manager Docker image...'
                sh 'docker version'
                sh 'docker build -t task-manager-api:${BUILD_NUMBER} .'
            }
        }

        stage('Docker Scout Security Scan') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-scout',
                        usernameVariable: 'DOCKERHUB_USER',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    )
                ]) {
                    sh '''
                        echo "$DOCKERHUB_TOKEN" | docker login \
                            --username "$DOCKERHUB_USER" \
                            --password-stdin
                    '''

                    sh """
                        docker-scout cves task-manager-api:${BUILD_NUMBER} \
                            --only-severity critical,high
                    """

                    sh 'docker logout'
                }
            }
        }

        stage('Verify AWS Credentials') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'aws-ecr-credentials',
                        usernameVariable: 'AWS_ACCESS_KEY_ID',
                        passwordVariable: 'AWS_SECRET_ACCESS_KEY'
                    )
                ]) {
                    sh '''
                        export AWS_DEFAULT_REGION=ap-southeast-2
                        aws sts get-caller-identity --no-cli-pager
                    '''
                }
            }
        }

        stage('Push Docker Image to AWS ECR') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'aws-ecr-credentials',
                        usernameVariable: 'AWS_ACCESS_KEY_ID',
                        passwordVariable: 'AWS_SECRET_ACCESS_KEY'
                    )
                ]) {
                    sh '''#!/bin/bash
                        set -euo pipefail

                        ECR_REGISTRY="936270100392.dkr.ecr.ap-southeast-2.amazonaws.com"
                        IMAGE_URI="${ECR_REGISTRY}/task-manager-api:${BUILD_NUMBER}"

                        echo "Logging in to AWS ECR..."

                        aws ecr get-login-password \
                            --region ap-southeast-2 | \
                            docker login \
                            --username AWS \
                            --password-stdin "$ECR_REGISTRY"

                        echo "Tagging Docker image..."
                        docker tag "task-manager-api:${BUILD_NUMBER}" "$IMAGE_URI"

                        echo "Pushing image to AWS ECR..."
                        docker push "$IMAGE_URI"

                        docker logout "$ECR_REGISTRY"

                        echo "Successfully pushed: $IMAGE_URI"
                    '''
                }
            }
        }
    }
}
