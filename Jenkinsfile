
pipeline {
    agent any

    options {
        skipDefaultCheckout()
        disableConcurrentBuilds()
    }

    environment {
        DEPLOY_PATH = 'C:\\inetpub\\wwwroot\\BulkyBook'
        APP_POOL = 'BulkyBook'
        WEBSITE_URL = 'http://localhost:8085'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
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
                bat 'dotnet publish BulkyWeb/BulkyBookWeb.csproj -c Release -o publish'
            }
        }

        stage('Archive Artifacts') {
            steps {
                archiveArtifacts artifacts: 'publish/**/*',
                                 fingerprint: true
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

                    Write-Host "Stopping Application Pool..."

                    if ((Get-WebAppPoolState -Name $pool).Value -ne "Stopped") {
                        Stop-WebAppPool -Name $pool
                    }

                    Wait-PoolState "Stopped"

                    Start-Sleep -Seconds 5

                    try {
                        Write-Host "Deploying application files..."

                        robocopy "$env:WORKSPACE\\publish" `
                            "$env:DEPLOY_PATH" `
                            /E /R:3 /W:5 `
                            /XF appsettings.json appsettings.Production.json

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
                                Write-Host "Website is running successfully."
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
            echo 'BulkyBook build, publish and deployment successful!'
        }

        failure {
            echo 'BulkyBook pipeline failed!'
        }
    }
}
