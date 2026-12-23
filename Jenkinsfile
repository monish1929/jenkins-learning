pipeline {
    agent any
    environment{
        APP_NAME:'jenkins_learning'
        APP_VERSION:'v1.0.0'
    }
    stages {
        stage('Information'){
            steps{
                echo "APP:${env.APP_NAME}"
                echo "VERSION:${env.APP_VERSION}"
                echo "BUILD:${env.BUILD_NUMBER}"
                echo "JOB:${env.JOB_NAME}"
            }
        }
        stage('build') {
            steps {
                bat 'javac Main.java'
            }
        }

        stage('run') {
            steps {
                bat 'java Main'
            }
        }
    }

    post {
        always {
            echo 'Pipeline execution completed'
        }

        success {
            echo 'Build successful'
        }

        failure {
            echo 'Build failed'
        }
    }
}
