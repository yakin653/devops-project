pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo '1. Clonage du code depuis GitHub...'
                // git 'https://github.com/yakin653/devops-project.git'
            }
        }
        stage('Build Backend') {
            steps {
                echo '2. Build Spring avec Maven...'
                // sh 'mvn clean package'
            }
        }
        stage('Build Frontend') {
            steps {
                echo '3. Build Angular avec npm...'
                // sh 'cd frontend && npm install && npm run build'
            }
        }
        stage('Docker Build') {
            steps {
                echo '4. Construction des images Docker...'
                // sh 'docker build -t backend:latest ./backend'
                // sh 'docker build -t frontend:latest ./frontend'
            }
        }
        stage('Deploy') {
            steps {
                echo '5. Déploiement sur Kubernetes...'
                // sh 'kubectl apply -f k8s/'
            }
        }
    }

    post {
        success {
            echo '✅ Pipeline réussi !'
        }
        failure {
            echo '❌ Pipeline échoué.'
        }
    }
}
