pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    environment {
        IMAGE = "dzilberman7/hello-world:${env.BUILD_NUMBER}"
    }

    stages {
        stage('Clone GitHub') {
            steps {
                checkout scm
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t hello-world:$BUILD_NUMBER .'
            }
        }

        stage('Tag Image') {
            steps {
                sh 'docker tag hello-world:$BUILD_NUMBER $IMAGE'
            }
        }

        stage('Trivy Scan') {
            steps {
                sh '''
                    docker run --rm \
                    -v /var/run/docker.sock:/var/run/docker.sock \
                    aquasec/trivy:latest image \
                    --scanners vuln --severity HIGH,CRITICAL \
                    --exit-code 0 "$IMAGE"
                '''
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_TOKEN'
                )]) {
                    sh '''
                        echo "$DOCKER_TOKEN" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push "$IMAGE"
                        docker logout
                    '''
                }
            }
        }
    }
}