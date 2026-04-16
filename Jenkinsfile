pipeline {
    agent any

    stages {
        stage('Clone') {
            steps {
                echo 'Cloning Successful'
            }
        }
    }
    stages {
        stage('Build') {
            steps {
                bat 'mvn clean package'
            }
        }
    }
}