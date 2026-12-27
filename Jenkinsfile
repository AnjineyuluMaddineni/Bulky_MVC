pipeline {
    agent any

    options {
        skipDefaultCheckout()
        disableConcurrentBuilds()
    }

    environment {
        DEPLOY_PATH = 'C:\\inetpub\\wwwroot\\BulkyBook'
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
                archiveArtifacts artifacts: 'publish/**/*', fingerprint: true
            }
        }

        stage('Deploy to IIS') {
            steps {
                powershell '''
                    $ErrorActionPreference = "Stop"

                    Import-Module WebAdministration

                    Stop-WebAppPool -Name "BulkyBook"

                    try {
                        Copy-Item -Path "publish\\*" `
                            -Destination $env:DEPLOY_PATH `
                            -Recurse -Force
                    }
                    finally {
                        Start-WebAppPool -Name "BulkyBook"
                    }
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