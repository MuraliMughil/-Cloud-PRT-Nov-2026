
pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'mughilvannan/lms-app'
        GITHUB_REPO = 'https://github.com/MuraliMughil/-Cloud-PRT-Nov-2026.git'
    }

    stages {

        stage('Git Checkout') {
            steps {
                deleteDir()

                git branch: 'master',
                    url: "${GITHUB_REPO}"
            }
        }

        stage('Verify Source Code') {
            steps {
                sh '''
                    echo "Checking repository files..."
                    ls -la

                    test -f Dockerfile
                    test -f index.html

                    echo "Required files found successfully!"
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build \
                    -t $DOCKER_IMAGE:$BUILD_NUMBER .

                    docker tag \
                    $DOCKER_IMAGE:$BUILD_NUMBER \
                    $DOCKER_IMAGE:latest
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
            echo 'FAILED: Check Jenkins Console Output.'
        }

        always {
            echo 'Pipeline execution completed.'
        }
    }
}
