
pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'rahulcreeder/jenkins-java-app'
        DOCKER_CREDENTIALS = 'dockerhub-credentials'
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/rahulchvan2006-cell/sonar.git'
            }
        }

        
stage('Build Application') {
    steps {
        bat '''
            set "JAVA_HOME=C:\\Program Files\\Java\\jdk-25.0.5.0.2"
            set "PATH=%JAVA_HOME%\\bin;%PATH%"

            "C:\\Maven\\apache-maven-3.10.2\\bin\\mvn.cmd" -version

            "C:\\Maven\\apache-maven-3.10.2\\bin\\mvn.cmd" clean package
        '''
    }
}
        stage('Build Docker Image') {
            steps {
                script {
                    docker.build("${DOCKER_IMAGE}:${BUILD_NUMBER}")
                }
            }
        }

        stage('Push Docker Image') {
            steps {
                script {
                    docker.withRegistry(
                        'https://index.docker.io/v1/',
                        DOCKER_CREDENTIALS
                    ) {
                        docker.image(
                            "${DOCKER_IMAGE}:${BUILD_NUMBER}"
                        ).push()

                        docker.image(
                            "${DOCKER_IMAGE}:${BUILD_NUMBER}"
                        ).push('latest')
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'Docker image successfully pushed to Docker Hub!'
        }

        failure {
            echo 'Pipeline execution failed!'
        }
    }
}
