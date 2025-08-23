pipeline {
  agent any
  stages {
    stage('Checkout'){ 
	  steps { 
	    checkout scm 
      } 
    }
    stage('Build'){ 
      steps{ 
        sh 'echo build && date' 
      } 
    }
    stage('Test'){ 
      steps{ 
        sh 'echo test && date' 
      } 
    }
    stage('Docker') {
      steps {
        sh 'docker version' // proves CLI works on VM
        sh 'docker run --rm busybox echo CI-OK'
      }
    }
  }
}
