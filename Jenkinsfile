pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git 'https://github.com/Monisha-Kantrapati/webapp.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'npm install'
            }
        }

        stage('Run App Test') {
            steps {
                bat 'node index.js'
            }
        }

    }
}