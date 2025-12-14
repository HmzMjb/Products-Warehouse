pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/HmzMjb/Products-Warehouse.git'
            }
        }
        stage('Build') {
            steps {
                sh 'echo "Building Products-Warehouse project..."'
            }
        }
        stage('Test') {
            steps {
                sh 'echo "Running simple test..."'
            }
        }
        stage('Notify') {
            steps {
                echo 'Pipeline completed successfully!'
            }
        }
    }
}
