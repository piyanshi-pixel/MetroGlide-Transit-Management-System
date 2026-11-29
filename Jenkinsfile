pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'C:\\Users\\ptrus\\composer\\composer install --no-interaction --prefer-dist'
            }
        }

        stage('Run Tests') {
            steps {
                bat 'C:\\xampp\\php\\php.exe artisan test'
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