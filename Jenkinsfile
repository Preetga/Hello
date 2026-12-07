pipeline {
    agent any

    tools {
        maven 'Maven-3.10'
    }

    environment {
        DOCKER_IMAGE = 'preethamlmd/jenkins-java-app'
        PATH = "/Users/preethamm/.docker/bin:/Applications/Docker.app/Contents/Resources/bin:${env.PATH}"
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Source code checked out.'
            }
        }

        stage('Build Application') {
            steps {
                dir('Calculator_new') {
                    sh 'mvn clean package'
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    /Users/preethamm/.docker/bin/docker build \
                        -t "$DOCKER_IMAGE:$BUILD_NUMBER" .
                '''
            }
        }

        stage('Push Docker Image') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'Slack',
                    usernameVariable: 'DOCKERHUB_USER',
                    passwordVariable: 'DOCKERHUB_PASSWORD'
                )]) {
                    sh '''
                        set +x
                        printf '%s' "$DOCKERHUB_PASSWORD" | \
                            /Users/preethamm/.docker/bin/docker login \
                            --username "$DOCKERHUB_USER" --password-stdin
                        /Users/preethamm/.docker/bin/docker push \
                            "$DOCKER_IMAGE:$BUILD_NUMBER"
                        /Users/preethamm/.docker/bin/docker push \
                            "$DOCKER_IMAGE:latest"
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Docker image successfully pushed to Docker Hub!'
        }
        failure {
            echo 'Pipeline execution failed!'
        }
    }
}
