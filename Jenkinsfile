pipeline {
    agent any

    stages {

        stage('Clone Repo') {
            steps {
                git 'https://github.com/Sinchana2229/web.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat "docker build -t sinchana2229/myapp ."
            }
        }

      stage('Push to Docker Hub') {
    steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
        usernameVariable: 'USER',
        passwordVariable: 'PASS')]) {

            bat "docker login -u %USER% -p %PASS%"
            bat "docker push sinchana2229/myapp:latest"
        }
    }
}

        stage('Run Container') {
            steps {
                bat "docker run -d -p 8080:80 sinchana2229/myapp"
            }
        }
    }
}
