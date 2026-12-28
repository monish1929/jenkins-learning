pipeline {
    agent any

    tools {
        maven 'Maven3'
    }

    stages {
        stage('Build and Test') {
            steps {
                bat 'mvn clean package'
            }
        }
    }

    post {
        success {
            echo 'All tests passed'
        }

        failure {
            echo 'Build or tests failed'
        }
    }
}
