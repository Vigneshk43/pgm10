pipeline {
    agent any

    stages {
        stage('Run App') {
            steps {
                bat 'C:\\Users\\STUDENT\\AppData\\Local\\Programs\\Python\\Python313\\python.exe app.py'
            }
        }

        stage('Build Image') {
            steps {
                bat '"C:\\Program Files\\Docker\\Docker\\resources\\bin\\docker.exe" build -t localhost:5000/abh-app:1 .'
            }
        }

        stage('Push Image') {
            steps {
                bat '"C:\\Program Files\\Docker\\Docker\\resources\\bin\\docker.exe" build -t localhost:5000/abh-app:1 .'
            }
        }
    }
}
