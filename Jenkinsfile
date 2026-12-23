pipeline {
    agent any
    parameters {
        string(
            name: 'APP_VERSION',
            defaultValue: 'v1.0.0',
            description: 'Enter application version'
        )

        choice(
            name: 'ENVIRONMENT',
            choices: ['DEV', 'TEST', 'PROD'],
            description: 'Select target environment'
        )

        booleanParam(
            name: 'RUN_TESTS',
            defaultValue: true,
            description: 'Enable testing'
        )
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
        stage('Tests'){
            when{
                expression{
                    return params.RUN_TESTS
                }
            }
            steps{
                echo 'running test...'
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
