pipeline {
    agent any

    tools {
        maven 'Maven3'
    }

    stages {
        stage('Check Maven') {
            steps {
                bat 'mvn --version'
            }
        }
    }
}
