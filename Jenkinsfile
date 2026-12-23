pipeline {
    agent any

    stages {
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
