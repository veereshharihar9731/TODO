
pipeline {
    agent none

    environment {
        DOCKER_IMAGE = "veereshharihar/todo-application"
        EC2_HOST = "3.107.178.25"
        APP_PORT = "2001"
    }

    stages {

        stage('Build Docker Image') {
            agent {
                label 'flask-build'
            }
            steps {
                checkout scm

                sh '''
                    docker build -t ${DOCKER_IMAGE}:${BUILD_NUMBER} .
                    docker save -o todo-image.tar ${DOCKER_IMAGE}:${BUILD_NUMBER}
                '''

                stash name: 'todo-image',
                      includes: 'todo-image.tar'
            }
        }

        stage('Test Docker Image') {
            agent {
                label 'flask-test'
            }
            steps {
                unstash 'todo-image'

                sh '''
                    docker load -i todo-image.tar

                    docker run --rm \
                      ${DOCKER_IMAGE}:${BUILD_NUMBER} \
                      python -c "
from app import app
client = app.test_client()
assert client.get('/health').status_code == 200
assert client.get('/').status_code == 200
print('Todo application tests passed')
"
                '''
            }
        }

        stage('Push to Docker Hub') {
            agent {
                label 'flask-deploy'
            }
            steps {
                unstash 'todo-image'

                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {
                    sh '''
                        docker load -i todo-image.tar

                        echo "$DOCKER_PASSWORD" |
                          docker login -u "$DOCKER_USER" --password-stdin

                        docker push ${DOCKER_IMAGE}:${BUILD_NUMBER}

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy to AWS EC2') {
            agent {
                label 'flask-deploy'
            }
            steps {
                sshagent(credentials: ['flask-ec2-ssh']) {
                    sh '''
                        ssh -o StrictHostKeyChecking=no \
                          jenkins-deploy@${EC2_HOST} "
                            docker pull ${DOCKER_IMAGE}:${BUILD_NUMBER}

                            mkdir -p /opt/todo-app/data

                            docker rm -f todo-app || true

                            docker run -d \
                              --name todo-app \
                              --restart unless-stopped \
                              -p 0.0.0.0:${APP_PORT}:5000 \
                              -v /opt/todo-app/data:/app/data \
                              ${DOCKER_IMAGE}:${BUILD_NUMBER}
                          "
                    '''
                }
            }
        }
    }
}
