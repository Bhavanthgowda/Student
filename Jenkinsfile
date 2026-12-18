pipeline {
    agent any
    triggers { pollSCM('H/2 * * * *'); githubPush() }
    options { skipDefaultCheckout(true); disableConcurrentBuilds(); timestamps() }
    environment { IMAGE = "campusflow-student:${BUILD_NUMBER}" }
    stages {
        stage('Checkout') { steps { checkout scm } }
        stage('Install and Validate') {
            steps { bat 'npm install'; bat 'npm run check'; bat 'npx newman --version' }
        }
        stage('Build Docker Image') { steps { bat 'docker build -t %IMAGE% .' } }
        stage('Deploy DEV') {
            steps {
                bat '''
                docker volume create campusflow-dev-data
                docker rm -f campusflow-dev 2>NUL
                docker run -d --name campusflow-dev --restart unless-stopped -p 3001:3000 -e NODE_ENV=development -e DATA_PROFILE=development -e "APP_NAME=CampusFlow DEV" -e DATA_DIR=/app/data -v campusflow-dev-data:/app/data %IMAGE%
                '''
                bat '''
                for /L %%i in (1,1,30) do (
                    curl.exe -fsS http://localhost:3001/health >NUL 2>&1
                    if not errorlevel 1 exit /b 0
                    timeout /t 2 /nobreak >NUL
                )
                exit /b 1
                '''
            }
        }
        stage('Test DEV') { steps { bat 'npx newman run tests/student-api.json --env-var "baseUrl=http://localhost:3001" --env-var "expectedEnvironment=development"' } }
        stage('Deploy TEST') {
            steps {
                bat '''
                docker volume create campusflow-test-data
                docker rm -f campusflow-test 2>NUL
                docker run -d --name campusflow-test --restart unless-stopped -p 3002:3000 -e NODE_ENV=test -e DATA_PROFILE=test -e "APP_NAME=CampusFlow TEST" -e DATA_DIR=/app/data -v campusflow-test-data:/app/data %IMAGE%
                '''
                bat '''
                for /L %%i in (1,1,30) do (
                    curl.exe -fsS http://localhost:3002/health >NUL 2>&1
                    if not errorlevel 1 exit /b 0
                    timeout /t 2 /nobreak >NUL
                )
                exit /b 1
                '''
            }
        }
        stage('Test TEST') { steps { bat 'npx newman run tests/student-api.json --env-var "baseUrl=http://localhost:3002" --env-var "expectedEnvironment=test"' } }
        stage('Production Approval') { steps { input message: 'DEV and TEST passed. Approve production?', ok: 'Approve Production' } }
        stage('Deploy PROD') {
            steps {
                bat '''
                docker volume create campusflow-prod-data
                docker rm -f campusflow-prod 2>NUL
                docker run -d --name campusflow-prod --restart unless-stopped -p 3003:3000 -e NODE_ENV=production -e DATA_PROFILE=production -e "APP_NAME=CampusFlow PROD" -e DATA_DIR=/app/data -v campusflow-prod-data:/app/data %IMAGE%
                '''
                bat '''
                for /L %%i in (1,1,30) do (
                    curl.exe -fsS http://localhost:3003/health >NUL 2>&1
                    if not errorlevel 1 exit /b 0
                    timeout /t 2 /nobreak >NUL
                )
                exit /b 1
                '''
            }
        }
        stage('Test PROD') { steps { bat 'npx newman run tests/student-api.json --env-var "baseUrl=http://localhost:3003" --env-var "expectedEnvironment=production"' } }
    }
    post { success { echo 'All environments deployed and tested.' } failure { echo 'Pipeline failed. Check Console Output.' } always { echo 'CampusFlow pipeline completed.' } }
}