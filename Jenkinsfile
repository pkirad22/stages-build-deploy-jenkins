pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                echo 'Compiling Java program'
                sh 'javac Hello.java'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Running Java program'
                sh 'java Hello'
            }
        }

    }
}