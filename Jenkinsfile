pipeline{
  agent any
  stages{
    stage('build'){
      step{
        bat 'javac Main.java'
      }
  }
    stage('run'){
      step{
        bat 'java Main'
      }
    }
  }
}
