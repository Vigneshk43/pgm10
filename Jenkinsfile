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
                bat 'C:\\Users\\STUDENT\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker build -t localhost:5000/abh-app:1 .'
            }
        }

        stage('Push Image') {
            steps {
               stage('Push Image') {
            steps {
                bat 'C:\\Users\\STUDENT\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe push localhost:5000/abh-app:1'
            }
        }
