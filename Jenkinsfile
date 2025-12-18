pipeline {
    agent {
        label 'remote-agent'  // Change this to your remote agent label
    }
    
    environment {
        DOCKER_IMAGE = 'jenkins-docker-app'
        DOCKER_TAG = "${env.BUILD_NUMBER}"
        CONTAINER_NAME = 'jenkins-app-container'
        APP_PORT = '3000'
        HOST_PORT = '8080'
    }
    
    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out code...'
                checkout scm
            }
        }
        
        stage('Build Docker Image') {
            steps {
                script {
                    echo "Building Docker image: ${DOCKER_IMAGE}:${DOCKER_TAG}"
                    sh """
                        docker build -t ${DOCKER_IMAGE}:${DOCKER_TAG} .
                        docker tag ${DOCKER_IMAGE}:${DOCKER_TAG} ${DOCKER_IMAGE}:latest
                    """
                }
            }
        }
        
        stage('Test Image') {
            steps {
                script {
                    echo 'Testing Docker image...'
                    sh """
                        docker run --rm ${DOCKER_IMAGE}:${DOCKER_TAG} node -v
                        docker run --rm ${DOCKER_IMAGE}:${DOCKER_TAG} npm -v
                    """
                }
            }
        }
        
        stage('Stop Old Container') {
            steps {
                script {
                    echo 'Stopping and removing old container if exists...'
                    sh """
                        docker stop ${CONTAINER_NAME} || true
                        docker rm ${CONTAINER_NAME} || true
                    """
                }
            }
        }
        
        stage('Deploy Container') {
            steps {
                script {
                    echo "Deploying container on port ${HOST_PORT}..."
                    sh """
                        docker run -d \
                            --name ${CONTAINER_NAME} \
                            -p ${HOST_PORT}:${APP_PORT} \
                            --restart unless-stopped \
                            ${DOCKER_IMAGE}:${DOCKER_TAG}
                    """
                }
            }
        }
        
        stage('Verify Deployment') {
            steps {
                script {
                    echo 'Verifying deployment...'
                    sh """
                        sleep 5
                        docker ps | grep ${CONTAINER_NAME}
                        curl -f http://localhost:${HOST_PORT}/health || exit 1
                    """
                }
            }
        }
        
        stage('Cleanup Old Images') {
            steps {
                script {
                    echo 'Cleaning up old Docker images...'
                    sh """
                        docker images ${DOCKER_IMAGE} --filter "before=${DOCKER_IMAGE}:${DOCKER_TAG}" -q | xargs -r docker rmi || true
                    """
                }
            }
        }
    }
    
    post {
        success {
            echo "Deployment successful! Application is running on port ${HOST_PORT}"
            echo "Access it at: http://<your-agent-ip>:${HOST_PORT}"
        }
        failure {
            echo 'Deployment failed!'
            sh "docker logs ${CONTAINER_NAME} || true"
        }
        always {
            echo "Pipeline execution completed for build ${BUILD_NUMBER}"
        }
    }
}