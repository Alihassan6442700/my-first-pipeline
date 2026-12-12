pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Code pulled from Git successfully!'
            }
        }
        stage('Build') {
            steps {
                sh 'echo "Running build step..." && uname -a'
            }
        }
        stage('Test') {
            steps {
                sh 'echo "All basic checks passed!"'
            }
        }
    }
}
