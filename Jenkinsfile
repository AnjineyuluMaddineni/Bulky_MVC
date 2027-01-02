
def notifyEmail(String status, String details) {
    try {
        emailext(
            to: 'anjineyulu.maddineni@gmail.com',
            subject: "BulkyBook ${env.TARGET_ENV ?: 'UNKNOWN'} - ${status} - #${env.BUILD_NUMBER}",
            body: """Status: ${status}
Environment: ${env.TARGET_ENV ?: 'Not configured'}
Branch: ${env.DEPLOY_BRANCH ?: 'Unknown'}
Build: ${env.BUILD_NUMBER}
Application: ${env.WEBSITE_URL ?: 'Not configured'}
Console: ${env.BUILD_URL}console

${details}
"""
        )
    } catch (org.jenkinsci.plugins.workflow.steps.FlowInterruptedException e) {
        throw e
    } catch (Exception e) {
        echo "Email notification failed: ${e.message}"
    }
}

pipeline {
    agent any

    parameters {
        booleanParam(
            name: 'TEST_ROLLBACK',
            defaultValue: false,
            description: 'Simulate deployment failure in DEV only'
        )
    }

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
                            env.BACKUP_ROOT = 'C:\\DeploymentBackups\\BulkyBook-DEV'
                            break

                        case 'stage':
                            env.TARGET_ENV = 'STAGE'
                            env.APP_POOL = 'BulkyBook-STAGE'
                            env.DEPLOY_PATH = 'C:\\inetpub\\wwwroot\\BulkyBook-STAGE'
                            env.WEBSITE_URL = 'http://localhost:8084'
                            env.BACKUP_ROOT = 'C:\\DeploymentBackups\\BulkyBook-STAGE'
                            break

                        case 'main':
                            env.TARGET_ENV = 'PROD'
                            env.APP_POOL = 'BulkyBook'
                            env.DEPLOY_PATH = 'C:\\inetpub\\wwwroot\\BulkyBook'
                            env.WEBSITE_URL = 'http://localhost:8085'
                            env.BACKUP_ROOT = 'C:\\DeploymentBackups\\BulkyBook-PROD'
                            break

                        default:
                            error("Deployment not allowed for branch: ${branch}")
                    }

                    if (params.TEST_ROLLBACK && env.TARGET_ENV != 'DEV') {
                        error('Rollback testing is allowed only in DEV.')
                    }

                    echo "Git Branch: ${branch}"
                    echo "Environment: ${env.TARGET_ENV}"
                    echo "Application Pool: ${env.APP_POOL}"
                    echo "Deployment Path: ${env.DEPLOY_PATH}"
                    echo "Website URL: ${env.WEBSITE_URL}"
                    echo "Backup Path: ${env.BACKUP_ROOT}"
                }
            }
        }

        stage('Check .NET SDK') {
            steps {
                bat 'dotnet --version'
            }
        }

        stage('SonarQube Begin') {
            when { expression { env.TARGET_ENV == 'DEV' } }
            steps {
                withSonarQubeEnv('SonarQube') {
                    bat 'dotnet sonarscanner begin /k:"BulkyBook" /d:sonar.host.url="%SONAR_HOST_URL%" /d:sonar.token="%SONAR_AUTH_TOKEN%"'
                }
            }
        }

        stage('Restore') {
            steps {
                bat 'dotnet restore Bulky.sln'
            }
        }

        stage('Build') {
            steps {
                bat 'dotnet build Bulky.sln -c Release --no-restore --no-incremental'
            }
        }

        stage('Test') {
            steps {
                bat 'dotnet test Bulky.sln -c Release --no-build'
            }
        }

        stage('SonarQube End') {
            when { expression { env.TARGET_ENV == 'DEV' } }
            steps {
                withSonarQubeEnv('SonarQube') {
                    bat 'dotnet sonarscanner end /d:sonar.token="%SONAR_AUTH_TOKEN%"'
                }
            }
        }

        stage('Quality Gate') {
            when { expression { env.TARGET_ENV == 'DEV' } }
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    script {
                        def gate = waitForQualityGate()
                        if (gate.status != 'OK') {
                            error("SonarQube Quality Gate failed: ${gate.status}")
                        }
                    }
                }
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
                script {
                    notifyEmail('APPROVAL REQUIRED', 'Review the production build and approve in Jenkins. Approval timeout: 30 minutes after the prompt appears.')
                }
                timeout(time: 30, unit: 'MINUTES') {
                    input message: 'Approve BulkyBook Production Deployment?',
                          ok: 'Deploy to Production'
                }
            }
        }

        stage('Deploy to IIS with Rollback') {
            steps {
                script {
                    env.ROLLBACK_STATUS_FILE = "rollback-status-${env.BUILD_NUMBER}.txt"
                }
                powershell '''
                    $ErrorActionPreference = "Stop"

                    $statusPath = Join-Path $env:WORKSPACE $env:ROLLBACK_STATUS_FILE
                    if (Test-Path $statusPath) { Remove-Item $statusPath -Force }

                    Import-Module WebAdministration

                    $pool = $env:APP_POOL
                    $deployPath = $env:DEPLOY_PATH
                    $publishPath = Join-Path $env:WORKSPACE "publish"
                    $backupRoot = $env:BACKUP_ROOT

                    $timestamp = Get-Date -Format "yyyyMMdd-HHmmss"

                    $backupPath = Join-Path $backupRoot "Build-$env:BUILD_NUMBER-$timestamp"

                    $backupReady = $false
                    $deploymentStarted = $false

                    function Wait-PoolState($expected) {

                        for ($i = 0; $i -lt 30; $i++) {

                            if ((Get-WebAppPoolState -Name $pool).Value -eq $expected) {
                                return
                            }

                            Start-Sleep -Seconds 2
                        }

                        throw "Application Pool did not reach $expected state."
                    }

                    function Stop-Pool {

                        Write-Host "Stopping Application Pool..."

                        if ((Get-WebAppPoolState -Name $pool).Value -ne "Stopped") {
                            Stop-WebAppPool -Name $pool
                        }

                        Wait-PoolState "Stopped"

                        Start-Sleep -Seconds 5
                    }

                    function Start-Pool {

                        Write-Host "Starting Application Pool..."

                        if ((Get-WebAppPoolState -Name $pool).Value -ne "Started") {
                            Start-WebAppPool -Name $pool
                        }

                        Wait-PoolState "Started"
                    }

                    function Copy-Files($source, $destination, $mode) {

                        $arguments = @(
                            $source
                            $destination
                            $mode
                            "/R:3"
                            "/W:5"
                            "/XJ"
                            "/XF"
                            "appsettings.json"
                            "appsettings.*.json"
                            "/XD"
                            (Join-Path $source "wwwroot/images/products")
                            (Join-Path $destination "wwwroot/images/products")
                        )

                        & robocopy @arguments

                        $result = $LASTEXITCODE

                        if ($result -ge 8) {
                            throw "Robocopy failed with exit code: $result"
                        }
                    }

                    function Test-Website {

                        for ($i = 1; $i -le 10; $i++) {

                            try {

                                $response = Invoke-WebRequest `
                                    -Uri $env:WEBSITE_URL `
                                    -UseBasicParsing `
                                    -TimeoutSec 30

                                if ($response.StatusCode -eq 200) {

                                    Write-Host "Website health check successful."

                                    return
                                }
                            }
                            catch {

                                Write-Host "Health check attempt $i failed."
                            }

                            Start-Sleep -Seconds 5
                        }

                        throw "Website health check failed."
                    }

                    Write-Host "Target Environment: $env:TARGET_ENV"
                    Write-Host "Deployment Path: $deployPath"
                    Write-Host "Backup Path: $backupPath"

                    if (!(Test-Path $deployPath -PathType Container)) {
                        throw "Deployment folder does not exist."
                    }

                    if (!(Test-Path $backupRoot -PathType Container)) {
                        throw "Backup root folder does not exist."
                    }

                    if (!(Test-Path (Join-Path $deployPath "BulkyBookWeb.dll"))) {
                        throw "Existing application DLL not found."
                    }

                    if (!(Test-Path (Join-Path $publishPath "BulkyBookWeb.dll"))) {
                        throw "Published application DLL not found."
                    }

                    Write-Host "Validating existing website..."

                    Test-Website

                    try {

                        Stop-Pool

                        Write-Host "Creating application backup..."

                        New-Item -ItemType Directory `
                            -Path $backupPath `
                            -ErrorAction Stop | Out-Null

                        Copy-Files $deployPath $backupPath "/E"

                        $existingHash = (Get-FileHash `
                            (Join-Path $deployPath "BulkyBookWeb.dll")).Hash

                        $backupHash = (Get-FileHash `
                            (Join-Path $backupPath "BulkyBookWeb.dll")).Hash

                        if ($existingHash -ne $backupHash) {
                            throw "Backup DLL verification failed."
                        }

                        $backupReady = $true

                        Write-Host "BACKUP SUCCESSFUL."
                        Write-Host "Backup location: $backupPath"

                        $deploymentStarted = $true

                        Write-Host "Deploying new application..."

                        Copy-Files $publishPath $deployPath "/E"

                        $sourceHash = (Get-FileHash `
                            (Join-Path $publishPath "BulkyBookWeb.dll")).Hash

                        $targetHash = (Get-FileHash `
                            (Join-Path $deployPath "BulkyBookWeb.dll")).Hash

                        if ($sourceHash -ne $targetHash) {
                            throw "Deployment DLL verification failed."
                        }

                        Write-Host "DLL verification successful."

                        Start-Pool

                        if ($env:TEST_ROLLBACK -eq "true") {

                            if ($env:TARGET_ENV -ne "DEV") {
                                throw "Rollback testing is allowed only in DEV."
                            }

                            throw "Intentional DEV failure for rollback testing."
                        }

                        Write-Host "Validating new deployment..."

                        Test-Website

                        Write-Host "DEPLOYMENT SUCCESSFUL."
                    }
                    catch {

                        $deploymentError = $_

                        Write-Host "Deployment failed: $deploymentError"

                        if ($backupReady -and $deploymentStarted) {

                            Write-Host "Starting automatic rollback..."
                            Set-Content -Path $statusPath -Value "ATTEMPTED" -Encoding ascii

                            try {

                                Stop-Pool

                                Copy-Files $backupPath $deployPath "/MIR"

                                $restoredHash = (Get-FileHash `
                                    (Join-Path $deployPath "BulkyBookWeb.dll")).Hash

                                if ($restoredHash -ne $backupHash) {
                                    throw "Rollback DLL verification failed."
                                }

                                Write-Host "Rollback DLL verification successful."

                                Start-Pool

                                Test-Website

                                Write-Host "ROLLBACK SUCCESSFUL."
                                Set-Content -Path $statusPath -Value "SUCCESS" -Encoding ascii
                            }
                            catch {

                                Set-Content -Path $statusPath -Value "FAILED" -Encoding ascii
                                throw "ROLLBACK FAILED. Manual recovery required. Backup: $backupPath. Error: $_"
                            }
                        }
                        elseif (!$deploymentStarted) {

                            Start-Pool
                        }

                        throw "Deployment failed: $deploymentError"
                    }

                    Write-Host "Applying backup retention policy..."

                    try {

                        Get-ChildItem $backupRoot -Directory |
                            Where-Object {
                                $_.Name -match '^Build-[0-9]+-[0-9]{8}-[0-9]{6}$' -and
                                (Test-Path (Join-Path $_.FullName "BulkyBookWeb.dll"))
                            } |
                            Sort-Object CreationTime -Descending |
                            Select-Object -Skip 5 |
                            Remove-Item -Recurse -Force

                        Write-Host "Backup retention completed."
                    }
                    catch {

                        Write-Warning "Backup cleanup failed: $_"
                    }

                    exit 0
                '''
            }
        }
    }

    post {

        success {
            echo "BulkyBook ${env.TARGET_ENV} deployment successful!"
            script { notifyEmail('SUCCESS', 'Deployment and website health check completed successfully.') }
        }

        failure {
            echo "BulkyBook pipeline failed. Check console output for deployment and rollback status."
            script {
                def status = 'FAILED'
                def details = 'Pipeline failed. Review the console output.'
                if (env.ROLLBACK_STATUS_FILE && fileExists(env.ROLLBACK_STATUS_FILE)) {
                    def rollback = readFile(env.ROLLBACK_STATUS_FILE).trim()
                    if (rollback == 'SUCCESS') {
                        status = 'ROLLBACK SUCCESSFUL'
                        details = 'Deployment failed. Previous application restored and health check passed. Build remains failed.'
                    } else if (rollback in ['FAILED', 'ATTEMPTED']) {
                        status = 'MANUAL RECOVERY REQUIRED'
                        details = 'Rollback failed or could not be confirmed. Review console and backup before recovery.'
                    }
                }
                notifyEmail(status, details)
            }
        }

        aborted {
            echo 'BulkyBook pipeline aborted.'
            script { notifyEmail('ABORTED', 'Pipeline aborted or approval timed out. Check console and application state.') }
        }
    }
}
