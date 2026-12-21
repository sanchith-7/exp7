pipeline {
    agent any

    stages {

        stage('Checkout Source code') {
            steps {
                echo 'Pulling code from Git repository...'
                checkout scm
            }
        }

        stage('Build & Execute Script') {
            steps {
                echo 'Running first.py...'
                bat 'python first.py'
            }
        }

        stage('Code Stability check') {
            steps {
                echo 'Verifying pipeline execution...'
                bat 'echo "Python script executed successfully!"'
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Pipeline executed successfully!'
        }
    }
}
