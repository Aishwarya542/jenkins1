
pipeline {
    agent any

    stages {

        stage('1. Checkout Code') {
            steps {
                echo 'Checking out GitHub repository'
            }
        }

        stage('2. Application Build & Test') {
            steps {
                bat '''
                "C:\\Users\\STUDENT\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" --version
                "C:\\Users\\STUDENT\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" app.py
                '''
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                bat 'docker build -t localhost:5000/myapp:latest .'
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                bat 'docker push localhost:5000/myapp:latest'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed!'
        }
    }
}
```
