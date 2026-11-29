
pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'mughilvannan/lms-app'
        GITHUB_REPO = 'https://github.com/MuraliMughil/-Cloud-PRT-Nov-2026.git'
    }

    stages {

        stage('Verify Source Code') {
            steps {
                sh '''
                    echo "Checking repository files..."
                    pwd
                    ls -la
                    test -f Dockerfile
                    test -f index.html
                    echo "Required files found!"
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t $DOCKER_IMAGE:$BUILD_NUMBER .
                    docker tag $DOCKER_IMAGE:$BUILD_NUMBER $DOCKER_IMAGE:latest
                '''
            }
        }

        stage('Docker Hub Login') {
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
                    '''
                }
            }
        }

        stage('Push Docker Image') {
            steps {
                sh '''
                    docker push $DOCKER_IMAGE:$BUILD_NUMBER
                    docker push $DOCKER_IMAGE:latest
                '''
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Docker image built and pushed!'
        }

        failure {
            echo 'FAILED: Check Console Output.'
        }
    }
}

stage('Deploy to Application Servers') {
    steps {
        sshagent(credentials: ['app-server-ssh']) {
            sh '''
                set -e

                for SERVER in 10.0.2.125 10.0.2.21
                do
                    echo "Deploying LMS to $SERVER"

                    ssh ubuntu@$SERVER "
                        sudo docker pull mughilvannan/lms-app:${BUILD_NUMBER}
                    "

                    ssh ubuntu@$SERVER "
                        sudo docker rm -f lms-app || true

                        sudo docker run -d \
                            --name lms-app \
                            --restart unless-stopped \
                            -p 80:80 \
                            mughilvannan/lms-app:${BUILD_NUMBER}
                    "

                    echo "Deployment completed on $SERVER"
                done
            '''
        }
    }
}

