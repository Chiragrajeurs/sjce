
pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5001"
        IMAGE_NAME = "abh-app"
        PYTHON = "/Library/Frameworks/Python.framework/Versions/3.10/bin/python3"
        DOCKER = "/Users/chiragrajeurs/.docker/bin/docker"
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                sh '"$PYTHON" app.py'
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                sh '"$DOCKER" build -t "$REGISTRY/$IMAGE_NAME:$BUILD_NUMBER" .'
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                sh '"$DOCKER" push "$REGISTRY/$IMAGE_NAME:$BUILD_NUMBER"'
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded! Image ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} is available locally and in the registry."
        }

        failure {
            echo "Pipeline failed. Please check the Jenkins console output."
        }
    }
}
