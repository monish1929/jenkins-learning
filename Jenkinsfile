pipeline {
    agent any

    environment {
        MY_SECRET = credentials('demo-id')
    }

    stages {
        stage('Verify Credential') {
            steps {
                bat '''
                    @echo off
                    if defined MY_SECRET (
                        echo Credential loaded successfully
                    ) else (
                        exit /b 1
                    )
                '''
            }
        }

        stage('Build') {
            steps {
                bat 'javac Main.java'
            }
        }

        stage('Run') {
            steps {
                bat 'java Main'
            }
        }
    }
}
