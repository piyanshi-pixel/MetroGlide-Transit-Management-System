pipeline {
    agent any

    environment {
        PATH = "C:\\xampp\\php;C:\\Users\\ptrus\\composer;${env.PATH}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'composer install --no-interaction --prefer-dist'
            }
        }

        stage('Prepare Laravel Environment') {
            steps {
                bat 'if not exist .env copy .env.example .env'
                bat 'php artisan key:generate --force'
            }
        }

        stage('Run Tests') {
            steps {
                bat 'php artisan test'
            }
        }
    }

    post {
        success {
            echo 'MetroGlide CI pipeline completed successfully.'
        }

        failure {
            echo 'MetroGlide CI pipeline failed.'
        }
    }
}