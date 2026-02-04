pipeline {
    agent {
        docker {
            image 'nginx:latest'
          
        }
    }

    stages {
        stage('Check NGINX') {
            steps {
                sh 'nginx -v'
            }
        }

        }
    }


