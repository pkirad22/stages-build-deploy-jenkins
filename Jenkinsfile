pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                echo 'Compiling Java program'
                bat 'javac Hello.java'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Running Java program'
                bat 'java Hello'
            }
        }

    }
}