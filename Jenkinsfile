pipeline {
    agent any

    options {
        skipDefaultCheckout()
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
    }

    post {
        success {
            echo 'BulkyBook build and publish successful!'
        }

        failure {
            echo 'BulkyBook pipeline failed!'
        }
    }
}