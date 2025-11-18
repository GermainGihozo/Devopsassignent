pipeline {
    agent any

    stages {
        stage('Clone') {
            steps {
                echo "Cloning repository..."
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo "Building project..."
                sh 'ls -la'   // Windows: bat "dir"
            }
        }

        stage('Test') {
            steps {
                echo "Running tests..."
                sh 'echo Running tests here'
            }
        }

        stage('Deploy') {
            steps {
                echo "Deploying..."
            }
        }
    }
}
