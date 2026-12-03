pipeline {
    agent any

    options {
        timestamps()
    }

    environment {
        PYTHON = 'C:\\Users\\semen\\AppData\\Local\\Programs\\Python\\Python313\\python.exe'
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Получение исходного кода'
                checkout scm
            }
        }

        stage('Backend Dependencies') {
            steps {
                bat '"%PYTHON%" -m venv venv'
                bat 'venv\\Scripts\\python.exe -m pip install --upgrade pip'
                bat 'venv\\Scripts\\python.exe -m pip install -r requirements.txt'
            }
        }

        stage('Backend Tests') {
            steps {
                bat 'venv\\Scripts\\python.exe -m pytest -v'
            }
        }

        stage('Frontend Dependencies') {
            steps {
                dir('client') {
                    bat 'npm ci'
                }
            }
        }

        stage('Frontend Build') {
            steps {
                dir('client') {
                    bat 'npm run build'
                }
            }
        }
        stage('Archive Artifacts') {
            steps {
                echo 'Публикация собранного приложения'
                archiveArtifacts artifacts: 'client/dist/**', fingerprint: true
            }
        }
    }

    post {
        success {
            echo 'CI Pipeline выполнен успешно!'
        }

        failure {
            echo 'CI Pipeline завершился с ошибкой!'
        }

        always {
            echo 'Выполнение Pipeline завершено.'
        }
    }
}