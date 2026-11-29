
pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'lms-app'
        APP1_HOST = '10.0.2.125'
        APP2_HOST = '10.0.2.21'
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'master',
                    url: 'https://github.com/ritiiks99/Online-Learning-Management-System-with-Automated-DevOps-Pipeline.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t lms-app:${BUILD_NUMBER} .
                '''
            }
        }

        stage('Push Docker Image') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_TOKEN'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_TOKEN" | docker login \
                          -u "$DOCKER_USER" --password-stdin

                        docker tag lms-app:${BUILD_NUMBER} \
                          $DOCKER_USER/lms-app:${BUILD_NUMBER}

                        docker push \
                          $DOCKER_USER/lms-app:${BUILD_NUMBER}

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy to Application Servers') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_TOKEN'
                    )
                ]) {
                    sshagent(credentials: ['app-servers-ssh']) {
                        sh '''
                            IMAGE="$DOCKER_USER/lms-app:${BUILD_NUMBER}"

                            for HOST in "$APP1_HOST" "$APP2_HOST"
                            do
                                ssh ubuntu@$HOST "
                                    docker pull $IMAGE &&
                                    (docker rm -f lms-app || true) &&
                                    docker run -d \
                                      --restart unless-stopped \
                                      --name lms-app \
                                      -p 8080:80 \
                                      $IMAGE
                                "
                            done
                        '''
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'LMS application deployed successfully!'
        }

        failure {
            echo 'Deployment failed. Check Console Output.'
        }
    }
}
