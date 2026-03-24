pipeline {
    agent any

    environment {
        DOCKER_HUB = 'neelam98760'
        IMAGE_NAME = 'hello-friends'
        NAMESPACE  = 'hello-friends'
    }

    stages {

        stage('Checkout') {
            steps {
                echo '=== Code pulled from GitHub ==='
                sh 'ls -la'
            }
        }

        stage('Build Image') {
            steps {
                echo '=== Building Docker image ==='
                sh "docker build -t ${DOCKER_HUB}/${IMAGE_NAME}:${BUILD_NUMBER} ."
                sh "docker build -t ${DOCKER_HUB}/${IMAGE_NAME}:latest ."
                echo 'Image built!'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                echo '=== Pushing to Docker Hub ==='
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'USER',
                    passwordVariable: 'PASS'
                )]) {
                    sh "docker login -u ${USER} -p ${PASS}"
                    sh "docker push ${DOCKER_HUB}/${IMAGE_NAME}:${BUILD_NUMBER}"
                    sh "docker push ${DOCKER_HUB}/${IMAGE_NAME}:latest"
                }
                echo 'Image pushed!'
            }
        }

        stage('Deploy to K8s') {
            steps {
                echo '=== Deploying to Kubernetes ==='
                sh """
                kubectl set image deployment/hello-friends \
                  hello-friends=${DOCKER_HUB}/${IMAGE_NAME}:${BUILD_NUMBER} \
                  -n ${NAMESPACE}
                """
                sh "kubectl rollout status deployment/hello-friends -n ${NAMESPACE}"
                echo 'Deployed!'
            }
        }

        stage('Verify') {
            steps {
                echo '=== Checking pods ==='
                sh "kubectl get pods -n ${NAMESPACE}"
                sh "kubectl get svc  -n ${NAMESPACE}"
                echo 'Website is LIVE!'
            }
        }

    }

    post {
        success {
            echo '================================'
            echo 'WEBSITE DEPLOYED SUCCESSFULLY!'
            echo '================================'
        }
        failure {
            echo 'PIPELINE FAILED - check logs!'
        }
    }
}
