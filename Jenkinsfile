
pipeline {
    agent any

    options {
        skipDefaultCheckout()
        disableConcurrentBuilds()
    }

    stages {

        stage('Checkout') {
            steps {
                script {
                    def scmVars = checkout scm

                    env.DEPLOY_BRANCH = (scmVars.GIT_BRANCH ?: env.GIT_BRANCH ?: '')
                        .replaceFirst(/^refs\/remotes\/origin\//, '')
                        .replaceFirst(/^refs\/heads\//, '')
                        .replaceFirst(/^origin\//, '')

                    echo "Detected Git Branch: ${env.DEPLOY_BRANCH}"
                }
            }
        }

        stage('Configure Environment') {
            steps {
                script {
                    def branch = env.DEPLOY_BRANCH

                    switch (branch) {

                        case 'develop':
                            env.TARGET_ENV = 'DEV'
                            env.APP_POOL = 'BulkyBook-DEV'
                            env.DEPLOY_PATH = 'C:\\inetpub\\wwwroot\\BulkyBook-DEV'
                            env.WEBSITE_URL = 'http://localhost:8083'
                            break

                        case 'stage':
                            env.TARGET_ENV = 'STAGE'
                            env.APP_POOL = 'BulkyBook-STAGE'
                            env.DEPLOY_PATH = 'C:\\inetpub\\wwwroot\\BulkyBook-STAGE'
                            env.WEBSITE_URL = 'http://localhost:8084'
                            break

                        case 'main':
                            env.TARGET_ENV = 'PROD'
                            env.APP_POOL = 'BulkyBook'
                            env.DEPLOY_PATH = 'C:\\inetpub\\wwwroot\\BulkyBook'
                            env.WEBSITE_URL = 'http://localhost:8085'
                            break

                        default:
                            error("Deployment not allowed for branch: ${branch}")
                    }

                    echo "Git Branch: ${branch}"
                    echo "Environment: ${env.TARGET_ENV}"
                    echo "Application Pool: ${env.APP_POOL}"
                    echo "Deployment Path: ${env.DEPLOY_PATH}"
                    echo "Website URL: ${env.WEBSITE_URL}"
                }
            }
        }

        stage('Check .NET SDK') {
            steps {
                bat 'dotnet --version'
            }
        }

        stage('Restore') {
            steps {
                bat 'dotnet restore Bulky.sln'
            }
        }

        stage('Build') {
            steps {
                bat 'dotnet build Bulky.sln -c Release --no-restore'
            }
        }

        stage('Test') {
            steps {
                bat 'dotnet test Bulky.sln -c Release --no-build'
            }
        }

        stage('Publish') {
            steps {
                powershell '''
                    $ErrorActionPreference = "Stop"

                    if (Test-Path "publish") {
                        Remove-Item "publish" -Recurse -Force
                    }
                '''

                bat 'dotnet publish BulkyWeb/BulkyBookWeb.csproj -c Release -o publish'
            }
        }

        stage('Archive Artifacts') {
            steps {
                archiveArtifacts artifacts: 'publish/**/*',
                                 fingerprint: true
            }
        }

        stage('Production Approval') {
            when {
                expression {
                    env.TARGET_ENV == 'PROD'
                }
            }

            steps {
                timeout(time: 30, unit: 'MINUTES') {
                    input message: 'Approve BulkyBook Production Deployment?',
                          ok: 'Deploy to Production'
                }
            }
        }

        stage('Deploy to IIS') {
            steps {
                powershell '''
                    $ErrorActionPreference = "Stop"

                    Import-Module WebAdministration

                    $pool = $env:APP_POOL

                    function Wait-PoolState($expected) {
                        for ($i = 0; $i -lt 30; $i++) {
                            if ((Get-WebAppPoolState -Name $pool).Value -eq $expected) {
                                return
                            }

                            Start-Sleep -Seconds 2
                        }

                        throw "Application Pool did not reach $expected state."
                    }

                    Write-Host "Deploying to $env:TARGET_ENV"

                    if (!(Test-Path $env:DEPLOY_PATH)) {
                        throw "Deployment folder does not exist."
                    }

                    try {
                        Write-Host "Stopping Application Pool..."

                        if ((Get-WebAppPoolState -Name $pool).Value -ne "Stopped") {
                            Stop-WebAppPool -Name $pool
                        }

                        Wait-PoolState "Stopped"

                        Start-Sleep -Seconds 5

                        Write-Host "Deploying application files..."

                        robocopy "$env:WORKSPACE\\publish" `
                            "$env:DEPLOY_PATH" `
                            /E /R:3 /W:5 `
                            /XF appsettings.json appsettings.*.json

                        $copyResult = $LASTEXITCODE

                        if ($copyResult -ge 8) {
                            throw "Robocopy failed: $copyResult"
                        }

                        $sourceHash = (Get-FileHash "$env:WORKSPACE\\publish\\BulkyBookWeb.dll").Hash

                        $targetHash = (Get-FileHash "$env:DEPLOY_PATH\\BulkyBookWeb.dll").Hash

                        if ($sourceHash -ne $targetHash) {
                            throw "DLL verification failed."
                        }

                        Write-Host "DLL verification successful."
                    }
                    finally {
                        Write-Host "Starting Application Pool..."

                        if ((Get-WebAppPoolState -Name $pool).Value -ne "Started") {
                            Start-WebAppPool -Name $pool
                        }

                        Wait-PoolState "Started"

                        Write-Host "Application Pool started."
                    }

                    exit 0
                '''
            }
        }

        stage('Website Health Check') {
            steps {
                powershell '''
                    $ErrorActionPreference = "Stop"

                    for ($i = 1; $i -le 10; $i++) {
                        try {
                            $response = Invoke-WebRequest `
                                -Uri $env:WEBSITE_URL `
                                -UseBasicParsing `
                                -TimeoutSec 30

                            if ($response.StatusCode -eq 200) {
                                Write-Host "$env:TARGET_ENV website is running successfully."
                                exit 0
                            }
                        }
                        catch {
                            Write-Host "Health check attempt $i failed."
                        }

                        Start-Sleep -Seconds 5
                    }

                    throw "Website health check failed."
                '''
            }
        }
    }

    post {
        success {
            echo "BulkyBook ${env.TARGET_ENV} deployment successful!"
        }

        failure {
            echo "BulkyBook pipeline failed. Check console output."
        }

        aborted {
            echo 'BulkyBook pipeline aborted.'
        }
    }
}
