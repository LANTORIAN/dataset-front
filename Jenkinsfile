pipeline {
    agent any

    triggers {
        // ponytail: cron vide — déclenché par notifyCommit Forgejo, ne polle jamais
        pollSCM('')
    }

    environment {
        REGISTRY = "registry.bluevaloris.com"
        APP_IMAGE = "dev/mind-front"
        DTRACK_URL = "http://10.8.0.1:8096"
        SONAR_SERVER = "sonar"
        COOLIFY_WEBHOOK = "https://coolify.bluevaloris.com/api/v1/deploy?uuid=mcvban0oa52fxg9opfxyc8u8&force=false"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Analyse & Build') {
            parallel {
                stage('Code Analysis (SonarQube)') {
                    steps {
                        script {
                            def scannerHome = tool 'SonarScanner'
                            withSonarQubeEnv("${SONAR_SERVER}") {
                                sh "${scannerHome}/bin/sonar-scanner -Dsonar.projectKey=dataset-front"
                            }
                        }
                    }
                }

                stage('Build & Push Image') {
                    steps {
                        script {
                            env.IMAGE_TAG = sh(returnStdout: true, script: 'git rev-parse --short=7 HEAD').trim()
                            docker.withRegistry("https://${REGISTRY}", 'harbor-robot-dev') {
                                sh '''
                                    if ! docker buildx version >/dev/null 2>&1; then
                                        echo "docker buildx missing/broken in this DOCKER_CONFIG - installing plugin"
                                        PLUGIN_DIR="${DOCKER_CONFIG:-$HOME/.docker}/cli-plugins"
                                        mkdir -p "$PLUGIN_DIR"
                                        BUILDX_VERSION="0.19.3"
                                        CID=$(docker create "docker/buildx-bin:${BUILDX_VERSION}" noop)
                                        docker cp "$CID:/buildx" "$PLUGIN_DIR/docker-buildx"
                                        docker rm "$CID" >/dev/null
                                        chmod +x "$PLUGIN_DIR/docker-buildx"
                                        docker buildx version
                                    fi
                                '''
                                def image = docker.build(
                                    "${REGISTRY}/${APP_IMAGE}:${env.IMAGE_TAG}",
                                    "--no-cache -f Dockerfile ."
                                )
                                image.push()
                            }
                        }
                    }
                }
            }
        }

        stage('Generate & Upload SBOM') {
            steps {
                script {
                    docker.image('aquasec/trivy:latest').inside('-u root:root -v /var/run/docker.sock:/var/run/docker.sock --entrypoint=') {
                        sh '''
                            mkdir -p /tmp/trivy-cache-shared && chmod 777 /tmp/trivy-cache-shared
                            trivy image --image-src docker --cache-dir /tmp/trivy-cache-shared --format cyclonedx --scanners vuln --output bom.json \\
                                "${REGISTRY}/${APP_IMAGE}:${IMAGE_TAG}"
                        '''
                    }
                }
                withCredentials([string(credentialsId: 'dependency-track-api-key', variable: 'DTRACK_API_KEY')]) {
                    sh '''
                        curl -fsS --max-time 30 -X POST "${DTRACK_URL}/api/v1/bom" \\
                            -H "X-Api-Key: $DTRACK_API_KEY" \\
                            -F "autoCreate=true" \\
                            -F "projectName=mind-front" \\
                            -F "projectVersion=${IMAGE_TAG}" \\
                            -F "bom=@bom.json"
                    '''
                }
            }
        }

        stage('Block on Critical Vulnerabilities') {
            steps {
                script {
                    docker.image('aquasec/trivy:latest').inside('-u root:root -v /var/run/docker.sock:/var/run/docker.sock --entrypoint=') {
                        sh '''
                            trivy image --image-src docker --cache-dir /tmp/trivy-cache-shared --scanners vuln \\
                                --ignore-unfixed --severity CRITICAL --exit-code 1 --format table \\
                                "${REGISTRY}/${APP_IMAGE}:${IMAGE_TAG}"
                        '''
                    }
                }
            }
        }

        stage('Promote latest') {
            steps {
                script {
                    docker.withRegistry("https://${REGISTRY}", 'harbor-robot-dev') {
                        sh '''
                            docker pull "${REGISTRY}/${APP_IMAGE}:${IMAGE_TAG}"
                            docker tag "${REGISTRY}/${APP_IMAGE}:${IMAGE_TAG}" "${REGISTRY}/${APP_IMAGE}:latest"
                            docker push "${REGISTRY}/${APP_IMAGE}:latest"
                        '''
                    }
                }
            }
        }

        stage('Deploy (Coolify)') {
            steps {
                withCredentials([string(credentialsId: 'COOLIFY_TOKEN', variable: 'COOLIFY_API_TOKEN')]) {
                    sh 'curl -sf -w "\\nHTTP Status: %{http_code}\\n" -H "Authorization: Bearer $COOLIFY_API_TOKEN" -X POST "$COOLIFY_WEBHOOK"'
                }
            }
        }
    }

    post {
        always {
            cleanWs()
        }
    }
}
