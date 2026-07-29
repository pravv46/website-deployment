pipeline {
    agent any

    environment {
        S3_BUCKET_NAME = 'prav-website-deploy'
        CLOUDFRONT_DISTRIBUTION_ID = 'E1YYRW8SYZOSES'
        AWS_CREDENTIALS_ID = 'aws-jenkins-user'
        AWS_DEFAULT_REGION = 'eu-north-1'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Sync to S3') {
            steps {
                withCredentials([[
                    $class: 'AmazonWebServicesCredentialsBinding',
                    credentialsId: "${AWS_CREDENTIALS_ID}"
                ]]) {
                    sh '''
                        aws s3 sync . s3://$S3_BUCKET_NAME \
                            --exclude ".git/*" \
                            --exclude ".github/*" \
                            --exclude "Jenkinsfile" \
                            --exclude "server.js" \
                            --exclude "package.json" \
                            --exclude "README.md" \
                            --delete
                    '''
                }
            }
        }

        stage('Invalidate CloudFront Cache') {
            steps {
                withCredentials([[
                    $class: 'AmazonWebServicesCredentialsBinding',
                    credentialsId: "${AWS_CREDENTIALS_ID}"
                ]]) {
                    sh '''
                        aws cloudfront create-invalidation \
                            --distribution-id $CLOUDFRONT_DISTRIBUTION_ID \
                            --paths "/*"
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Deployment to AWS S3 / CloudFront completed successfully.'
        }
        failure {
            echo 'Build or deployment failed. Check the logs above.'
        }
    }
}
