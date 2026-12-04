pipeline {
    agent any

    parameters {
        string(
            name: 'CI_BUILD_NUMBER',
            defaultValue: '1',
            description: 'Successful main CI build number to deploy'
        )

        choice(
            name: 'ENVIRONMENT',
            choices: ['DEV', 'TEST', 'ACC', 'PROD'],
            description: 'Deployment environment'
        )
    }

    stages {
        stage('Validate Parameters') {
            steps {
                script {
                    if (!(params.CI_BUILD_NUMBER ==~ /^[0-9]+$/)) {
                        error('CI_BUILD_NUMBER must contain only numbers.')
                    }

                    def deployments = [
                        DEV: [
                            port: '8081',
                            container: 'react-task-tracker-dev',
                            image: 'react-task-tracker:dev'
                        ],
                        TEST: [
                            port: '8082',
                            container: 'react-task-tracker-test',
                            image: 'react-task-tracker:test'
                        ],
                        ACC: [
                            port: '8083',
                            container: 'react-task-tracker-acc',
                            image: 'react-task-tracker:acc'
                        ],
                        PROD: [
                            port: '8084',
                            container: 'react-task-tracker-prod',
                            image: 'react-task-tracker:prod'
                        ]
                    ]

                    def deployment = deployments[params.ENVIRONMENT]

                    if (deployment == null) {
                        error('Invalid deployment environment.')
                    }

                    env.DEPLOYMENT_PORT = deployment.port
                    env.CONTAINER_NAME = deployment.container
                    env.IMAGE_NAME = deployment.image

                    currentBuild.description =
                        "CI #${params.CI_BUILD_NUMBER} -> ${params.ENVIRONMENT}"
                }
            }
        }

        stage('Download CI Artifact') {
            steps {
                copyArtifacts(
                    projectName: 'react-task-tracker/main',
                    selector: specific("${params.CI_BUILD_NUMBER}"),
                    filter: "react-app-${params.CI_BUILD_NUMBER}.tar.gz",
                    fingerprintArtifacts: true
                )
            }
        }

        stage('Extract Artifact') {
            steps {
                sh """
                    set -eu

                    tar -xzf react-app-${params.CI_BUILD_NUMBER}.tar.gz

                    test -d dist
                    test -f Dockerfile

                    echo "Artifact extracted successfully."
                """
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t "$IMAGE_NAME" .
                '''
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    set -eu

                    docker rm -f "$CONTAINER_NAME" 2>/dev/null || true

                    docker run -d \
                        --name "$CONTAINER_NAME" \
                        --restart unless-stopped \
                        -p "$DEPLOYMENT_PORT:80" \
                        "$IMAGE_NAME"

                    echo "Deployment successful!"
                    echo "Environment: $ENVIRONMENT"
                    echo "Port: $DEPLOYMENT_PORT"
                '''
            }
        }
    }
}
