pipeline {
    agent any

    tools {
        maven 'Maven-3.10'
    }

    environment {
        DOCKER_IMAGE = 'preethamlmd/jenkins-java-app'
        DOCKER_CREDENTIALS = 'dockerhub-credentials'
        PATH+DOCKER = '/Users/preethamm/.docker/bin'

    }

    stages {
        stage('Checkout') {
            steps {
                // Jenkins already checks out the repository for a Pipeline-from-SCM job.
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
                script {
                    docker.build("${DOCKER_IMAGE}:${BUILD_NUMBER}")
                }
            }
        }

        stage('Push Docker Image') {
            steps {
                script {
                    docker.withRegistry('https://index.docker.io/v1/', DOCKER_CREDENTIALS) {
                        docker.image("${DOCKER_IMAGE}:${BUILD_NUMBER}").push()
                        docker.image("${DOCKER_IMAGE}:${BUILD_NUMBER}").push('latest')
                    }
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
