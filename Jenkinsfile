pipeline {
    agent any

    environment {
        DOCKER_REPO = "ali280221/devops-ci-lab"
    }

    stages {
        stage('Validate Files') {
            steps {
                sh '''
                    test -f index.html
                    grep -q "Version: 1.0" index.html
                    echo "HTML validation passed."
                '''
            }
        }

        stage('Package Artifact') {
            steps {
                sh '''
                    rm -rf dist
                    mkdir -p dist
                    cp index.html dist/
                    tar -czf devops-ci-lab-${BUILD_NUMBER}.tar.gz -C dist .
                    ls -lh devops-ci-lab-${BUILD_NUMBER}.tar.gz
                    mkdir -p smoke-test
                    tar -xzf devops-ci-lab-${BUILD_NUMBER}.tar.gz -C smoke-test
                    test -f smoke-test/index.html
                    rm -rf smoke-test
                    echo "Artifact smoke test passed."
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t devops-ci-lab:${BUILD_NUMBER} .
                    docker images | grep devops-ci-lab
                '''
            }
        }

        stage('Container Smoke Test') {
            steps {
                sh '''
                    CONTAINER_NAME="smoke-devops-ci-lab-${BUILD_NUMBER}"
                    docker run -d --name ${CONTAINER_NAME} devops-ci-lab:${BUILD_NUMBER}
                    sleep 2
                    CONTAINER_IP=$(docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' ${CONTAINER_NAME})
                    curl -sf http://${CONTAINER_IP}:80 | grep -q "Version: 1.0"
                    docker stop ${CONTAINER_NAME}
                    docker rm ${CONTAINER_NAME}
                '''
            }
            post {
                always {
                    sh '''
                        CONTAINER_NAME="smoke-devops-ci-lab-${BUILD_NUMBER}"
                        docker rm -f ${CONTAINER_NAME} || true
                    '''
                }
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker tag devops-ci-lab:${BUILD_NUMBER} ${DOCKER_REPO}:${BUILD_NUMBER}
                        docker tag devops-ci-lab:${BUILD_NUMBER} ${DOCKER_REPO}:latest
                        docker push ${DOCKER_REPO}:${BUILD_NUMBER}
                        docker push ${DOCKER_REPO}:latest
                        docker logout
                    '''
                }
            }
        }

        stage('Deploy Live Container') {
            steps {
                sh '''
                    LIVE_CONTAINER="devops-ci-lab-live"
                    docker stop ${LIVE_CONTAINER} || true
                    docker rm ${LIVE_CONTAINER} || true
                    docker run -d --name ${LIVE_CONTAINER} -p 8081:80 ${DOCKER_REPO}:${BUILD_NUMBER}
                    sleep 2
                    LIVE_IP=$(docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' ${LIVE_CONTAINER})
                    curl -sf http://${LIVE_IP}:80 | grep -q "Version: 1.0"
                    echo "Live container deployed on http://localhost:8081 (IP: ${LIVE_IP})"
                '''
            }
        }
      
     }

    post {
        success {
            archiveArtifacts artifacts: "devops-ci-lab-${BUILD_NUMBER}.tar.gz", fingerprint: true
            echo "Archived devops-ci-lab-${BUILD_NUMBER}.tar.gz successfully!"
        }
    }
}
