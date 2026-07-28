pipeline {
    agent any

    environment {
        AZURE_WEBAPP_NAME = 'YOUR-AZURE-WEBAPP-NAME'      // e.g. praveen-devops-site
        AZURE_RESOURCE_GROUP = 'YOUR-RESOURCE-GROUP-NAME'  // e.g. praveen-rg
        AZURE_CREDENTIALS_ID = 'azure-service-principal'   // Jenkins credential ID
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('Package') {
            steps {
                sh 'zip -r app.zip . -x "*.git*"'
            }
        }

        stage('Azure Login') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: "${AZURE_CREDENTIALS_ID}",
                    usernameVariable: 'AZURE_CLIENT_ID',
                    passwordVariable: 'AZURE_CLIENT_SECRET'
                )]) {
                    sh '''
                        az login --service-principal \
                            -u "$AZURE_CLIENT_ID" \
                            -p "$AZURE_CLIENT_SECRET" \
                            --tenant "$AZURE_TENANT_ID"
                    '''
                }
            }
        }

        stage('Deploy to Azure App Service') {
            steps {
                sh '''
                    az webapp deploy \
                        --resource-group "$AZURE_RESOURCE_GROUP" \
                        --name "$AZURE_WEBAPP_NAME" \
                        --src-path app.zip \
                        --type zip
                '''
            }
        }
    }

    post {
        success {
            echo 'Deployment to Azure App Service completed successfully.'
        }
        failure {
            echo 'Build or deployment failed. Check the logs above.'
        }
        always {
            sh 'az logout || true'
        }
    }
}
