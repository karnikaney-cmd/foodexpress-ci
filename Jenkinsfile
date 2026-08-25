pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                bat '"C:\\Users\\Aney karnik\\AppData\\Local\\Programs\\Python\\Python311\\python.exe" -m pip install pytest'
            }
        }

        stage('Test') {
            steps {
                bat '"C:\\Users\\Aney karnik\\AppData\\Local\\Programs\\Python\\Python311\\python.exe" -m pytest'
            }
        }
    }
}