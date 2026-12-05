
pipeline {
    agent any

    options {
        disableConcurrentBuilds()
        skipDefaultCheckout(true)
    }

    environment {
        MYSQL_ROOT_PASSWORD = credentials('mysql-root-password')
        MYSQL_APP_PASSWORD = credentials('mysql-app-password')
        COMPOSE_PROJECT_NAME = 'devops-project-two-tier-flask-app'
    }

    stages {
        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('Validate Configuration') {
            steps {
                sh 'docker compose config --quiet'
            }
        }

        stage('Build Image') {
            steps {
                sh 'docker compose build flask-app'
            }
        }

        stage('Deploy Application') {
            steps {
                sh 'docker compose up -d --no-build --wait'
            }
        }

        stage('Verify Deployment') {
            steps {
                sh 'docker compose ps'
                sh 'curl -f http://127.0.0.1:5000/'
            }
        }
    }

    post {
        success {
            echo 'Application deployed successfully!'
        }

        failure {
            echo 'Pipeline failed. Investigate console output.'
        }
    }
}
