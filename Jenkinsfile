pipeline {
    agent any
    
    triggers {
        cron('0 0 * * *')
    } 
    
    stages {
        stage('Git Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/SamirChowdhary24/newDevOpsProj', credentialsId: 'github-credentials'
            }
        } 
        
        stage('Check Disk Usage') {
            steps {
                script {
                    sh '''
                        chmod +x script1.sh
                        ./script1.sh
                        echo 'Disk usage check completed'
                    '''
                }
            }
        } 
        
        stage('Process Management') {
            steps {
                script {
                    sh '''
                        chmod +x script1_2.sh
                        ./script1_2.sh
                        echo 'Process management completed'
                    '''
                }
            }
        }
    } 
    
    post {
        failure {
            mail to: 'samirkabbr@gmail.com',
                 subject: 'CRITICAL: Job ${env.JOB_NAME} [${env.BUILD_NUMBER}]',
                 body: 'FAILED: Job ${env.JOB_NAME} [${env.BUILD_NUMBER}]: Check console output at ${env.BUILD_URL}'
        }
    }
}