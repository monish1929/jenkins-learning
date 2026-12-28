pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                bat 'javac Main.java'
            }
        }

        stage('Parallel Tasks') {
            parallel {
                stage('Task A') {
                    steps {
                        echo 'Task A started'
                        sleep time: 5, unit: 'SECONDS'
                        echo 'Task A finished'
                    }
                }

                stage('Task B') {
                    steps {
                        echo 'Task B started'
                        sleep time: 5, unit: 'SECONDS'
                        echo 'Task B finished'
                    }
                }
            }
        }

        stage('Run') {
            steps {
                bat 'java Main'
            }
        }
    }
}
