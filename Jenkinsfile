pipeline {
    agent any

    options {
        disableConcurrentBuilds()
        skipDefaultCheckout()
        timestamps()
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Docker Environment') {
            steps {
                bat 'docker version'
                bat 'docker compose version'
                bat 'docker compose config'
            }
        }

        stage('Docker Build') {
            steps {
                bat 'docker compose build'
            }
        }

        stage('Backend Tests') {
            steps {
                bat 'docker run --rm museum-backend:1.0 python -m pytest -v'
            }
        }

        stage('Deploy') {
            steps {
                bat 'docker compose up -d --no-build --force-recreate'
                bat 'docker compose ps'
            }
        }

        stage('Health Check') {
            steps {
                powershell '''
                    $ErrorActionPreference = "Stop"
                    $urls = @(
                        "http://localhost:8081/",
                        "http://localhost:8081/admin/login/",
                        "http://localhost:8081/static/admin/css/base.css"
                    )

                    foreach ($url in $urls) {
                        $ok = $false

                        for ($i = 0; $i -lt 15; $i++) {
                            try {
                                $response = Invoke-WebRequest $url -UseBasicParsing -TimeoutSec 5
                                if ($response.StatusCode -eq 200) {
                                    Write-Host "$url : OK"
                                    $ok = $true
                                    break
                                }
                            } catch {
                                Start-Sleep -Seconds 2
                            }
                        }

                        if (-not $ok) {
                            throw "Health check failed: $url"
                        }
                    }
                '''
            }
        }
    }

    post {
        success {
            echo 'CI/CD completed successfully'
        }

        failure {
            echo 'CI/CD failed'
        }
    }
}
