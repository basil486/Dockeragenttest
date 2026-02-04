pipeline {
    agent {
        docker {
            image 'nginx:latest'
            args '-p 8080:80'
        }
    }

    stages {
        stage('Check NGINX') {
            steps {
                sh 'nginx -v'
            }
        }

        stage('List Files') {
            steps {
                sh 'ls -l /usr/share/nginx/html'
            }
        }
    }
}

