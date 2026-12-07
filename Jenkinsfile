
pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "veereshharihar/todo-application"
        CONTAINER_NAME = "todo-app"
    }

    stages {

        stage('Checkout Source Code') {
            steps {
                echo 'Checking out Todo application source code'
                checkout scm
            }
        }

        stage('Validate HTML Application') {
            steps {
                echo 'Validating application files'

                sh '''
                    test -f index.html
                    test -f style.css
                    test -f script.js

                    echo "All application files are available"
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Todo application Docker image'

                sh '''
                    docker build -t ${DOCKER_IMAGE}:${BUILD_NUMBER} .
                    docker tag ${DOCKER_IMAGE}:${BUILD_NUMBER} ${DOCKER_IMAGE}:latest
                '''
            }
        }

        stage('Test Docker Image') {
            steps {
                echo 'Testing Docker image'

                sh '''
                    docker run -d \
                        --name todo-test \
                        -p 8085:80 \
                        ${DOCKER_IMAGE}:${BUILD_NUMBER}

                    sleep 3

                    curl --fail http://localhost:8085/

                    docker rm -f todo-test
                '''
            }
        }

        stage('Push Image to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login \
                            -u "$DOCKER_USER" --password-stdin

                        docker push ${DOCKER_IMAGE}:${BUILD_NUMBER}
                        docker push ${DOCKER_IMAGE}:latest

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy Todo Application') {
            steps {
                echo 'Deploying Todo application'

                sh '''
                    docker rm -f ${CONTAINER_NAME} || true

                    docker run -d \
                        --name ${CONTAINER_NAME} \
                        -p 8080:80 \
                        --restart unless-stopped \
                        ${DOCKER_IMAGE}:${BUILD_NUMBER}

                    sleep 3

                    curl --fail http://localhost:8080/
                '''
            }
        }
    }

    post {
        success {
            echo 'Todo application CI/CD pipeline completed successfully!'
        }

        failure {
            echo 'Todo application CI/CD pipeline failed!'
        }

        always {
            echo 'Pipeline execution completed'
        }
    }
}
