pipeline {
    agent any

    tools {
        jdk 'JDK-25'
        maven 'Maven-3.10'
    }

    stages {
        stage('Build and Test') {
            steps {
                dir('Calculator_new') {
                    sh 'mvn clean verify'
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                dir('Calculator_new') {
                    withSonarQubeEnv('SonarQube-Local') {
                        sh 'mvn sonar:sonar -Dsonar.projectKey=sqa_7cf2d77faad818190de16a0c003c4af49893cdcc'
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'Build, tests, and SonarQube analysis succeeded.'
        }
        failure {
            echo 'Pipeline failed. Check the Console Output.'
        }
    }
}
