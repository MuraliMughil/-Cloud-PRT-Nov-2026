pipeline {
    agent any

    environment {
        DOCKER_USER = 'mughilvannan'
        IMAGE_NAME = 'lms-app'
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {

        stage('Verify Source Code') {
            steps {
                sh '''
                    echo "Checking repository files..."
                    test -f Dockerfile
                    test -f index.html
                    echo "Required files found!"
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t $DOCKER_USER/$IMAGE_NAME:$IMAGE_TAG .
                    docker tag $DOCKER_USER/$IMAGE_NAME:$IMAGE_TAG \
                        $DOCKER_USER/$IMAGE_NAME:latest
                '''
            }
        }

        stage('Docker Hub Login') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER_CRED',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login \
                            -u "$DOCKER_USER_CRED" --password-stdin
                    '''
                }
            }
        }

        stage('Push Docker Image') {
            steps {
                sh '''
                    docker push $DOCKER_USER/$IMAGE_NAME:$IMAGE_TAG
                    docker push $DOCKER_USER/$IMAGE_NAME:latest
                '''
            }
        }

        stage('Deploy to Application Servers') {
            steps {
                sshagent(credentials: ['app-server-ssh']) {
                    sh '''
                        set -e

                        for SERVER in 10.0.2.125 10.0.2.21
                        do
                            echo "Deploying to $SERVER"

                            ssh -o BatchMode=yes ubuntu@$SERVER "
                                sudo docker pull $DOCKER_USER/$IMAGE_NAME:$IMAGE_TAG &&
                                sudo docker rm -f lms-app || true
                            "

                            ssh ubuntu@$SERVER "
                                sudo docker run -d \
                                    --name lms-app \
                                    --restart unless-stopped \
                                    -p 80:80 \
                                    $DOCKER_USER/$IMAGE_NAME:$IMAGE_TAG
                            "

                            echo "Deployment completed on $SERVER"
                        done
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: LMS application deployed to both servers!'
        }

        failure {
            echo 'FAILURE: Check Jenkins console output.'
        }
    }
}
