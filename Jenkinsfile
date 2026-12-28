pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "ali280221/devops-ci-lab"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Validate') {
            steps {
                sh '''
                    ls -la
                    test -f Dockerfile
                    test -f k8s-deployment.yaml
                '''
            }
        }

        stage('Build & Push Image') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker build -t ${DOCKER_IMAGE}:${BUILD_NUMBER} -t ${DOCKER_IMAGE}:latest .
                        docker push ${DOCKER_IMAGE}:${BUILD_NUMBER}
                        docker push ${DOCKER_IMAGE}:latest
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh '''
                    kubectl apply --dry-run=client -f k8s-deployment.yaml
                    kubectl apply -f k8s-deployment.yaml
                    kubectl set image deployment/devops-ci-lab web=${DOCKER_IMAGE}:${BUILD_NUMBER}
                    kubectl rollout status deployment/devops-ci-lab --timeout=120s
                '''
            }
        }
    }

    post {
        failure {
            sh '''
                kubectl get pods -l app=devops-ci-lab -o wide || true
                kubectl rollout history deployment/devops-ci-lab || true
            '''
        }
        cleanup {
            sh 'echo "Pipeline finished with status: ${currentBuild.currentResult}"'
        }
    }
}
