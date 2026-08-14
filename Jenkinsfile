pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                echo 'Starting Build Stage...'
                echo 'Building the application...'
            }
        }

        stage('Test') {
            steps {
                echo 'Starting Test Stage...'
                echo 'Testing the application...'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Starting Deploy Stage...'
                echo 'Deploying the application...'
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'CI/CD Pipeline failed!'
        }
    }
}
