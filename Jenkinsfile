pipeline {
    agent any

    environment {
        APP_NAME = 'devops-ci-lab'
        BUILD_DIR = 'dist'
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
                    rm -rf ${BUILD_DIR}
                    mkdir -p ${BUILD_DIR}
                    cp index.html ${BUILD_DIR}/
                    tar -czf ${APP_NAME}-${BUILD_NUMBER}.tar.gz -C ${BUILD_DIR} .
                    ls -lh ${APP_NAME}-${BUILD_NUMBER}.tar.gz
                    mkdir -p smoke-test
                tar -xzf ${APP_NAME}-${BUILD_NUMBER}.tar.gz -C smoke-test
                test -f smoke-test/index.html
                rm -rf smoke-test
                echo "Artifact smoke test passed."
                '''
            }
        }
        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t ${APP_NAME}:${BUILD_NUMBER} .
                    docker images | grep ${APP_NAME}
                '''
            }
        } 
    }

    post {
        success {
            archiveArtifacts artifacts: '*.tar.gz', fingerprint: true
            echo "Archived ${APP_NAME}-${BUILD_NUMBER}.tar.gz successfully!"
        }
        failure {
            echo "Pipeline failed! Check the failing shell command above."
        }
    }
}
