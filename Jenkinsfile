
pipeline {
    agent any

    triggers {
        githubPush()
    }

    environment {
        DEPLOY_HOST = '44.204.104.169'
        DEPLOY_USER = 'deploy'
        DEPLOY_DIR = '/var/www/html'
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Cloning GitHub repository'
                checkout scm
            }
        }

        stage('Validate') {
            steps {
                sh 'test -s index.html'
                echo 'index.html found successfully'
            }
        }

        stage('Deploy') {
            steps {
                withCredentials([
                    sshUserPrivateKey(
                        credentialsId: 'deploy-server-ssh',
                        keyFileVariable: 'DEPLOY_KEY'
                    )
                ]) {
                    sh '''
                        set -eu

                        scp -i "$DEPLOY_KEY" \
                        -o BatchMode=yes \
                        -o StrictHostKeyChecking=yes \
                        index.html \
                        "${DEPLOY_USER}@${DEPLOY_HOST}:${DEPLOY_DIR}/index.html.new"

                        ssh -i "$DEPLOY_KEY" \
                        -o BatchMode=yes \
                        -o StrictHostKeyChecking=yes \
                        "${DEPLOY_USER}@${DEPLOY_HOST}" \
                        "mv ${DEPLOY_DIR}/index.html.new ${DEPLOY_DIR}/index.html"
                    '''
                }
            }
        }

        stage('Verify') {
            steps {
                sh 'curl -f http://${DEPLOY_HOST}/'
                echo 'Website deployed successfully!'
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline Successful!'
        }
        failure {
            echo 'CI/CD Pipeline Failed!'
        }
    }
}

