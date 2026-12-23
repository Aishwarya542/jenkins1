```groovy
pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                echo 'Downloading source code from GitHub'
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                echo 'Checking Python version'

                bat '"C://Users//STUDENT//AppData//Local//Programs//Python//Python313//python.exe" --version'

                echo 'Running Python application'

                bat '"C://Users//STUDENT//AppData//Local//Programs//Python//Python313//python.exe" app.py'
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                echo 'Building Docker image'

                bat 'docker build -t localhost:5000/myapp:latest .'
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                echo 'Pushing Docker image'

                bat 'docker push localhost:5000/myapp:latest'
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: All pipeline stages completed!'
        }

        failure {
            echo 'ERROR: Pipeline execution failed!'
        }
    }
}
