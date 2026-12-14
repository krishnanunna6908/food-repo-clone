pipeline {
    agent any

    triggers {
        pollSCM('H/5 * * * *')
    }

    stages {
        stage('Checkout & Verify') {
            steps {
                sh 'pwd && ls -la'
            }
        }

        stage('Build') {
            steps {
                sh 'echo "Build stage completed"'
            }
        }

        stage('Test') {
            steps {
                sh 'echo "Test stage completed"'
            }
        }

        stage('Deploy') {
            steps {
                sh 'mkdir -p /tmp/food-fiesta-deploy && cp -r . /tmp/food-fiesta-deploy/'
                sh 'echo "Deployed to /tmp/food-fiesta-deploy"'
            }
        }
    }

    post {
        success {
            echo 'Pipeline finished cleanly.'
        }
        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}
