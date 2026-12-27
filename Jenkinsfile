pipeline {
    agent any

    environment {
        // Identifiant des credentials Docker Hub enregistrés dans Jenkins
        DOCKER_CREDENTIALS_ID = 'dockerhub-credentials'
        IMAGE_REPO = 'repo1'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Test') {
            steps {
                sh 'chmod +x mvnw && ./mvnw test -B'
            }
            post {
                always {
                    // Publie le rapport de tests JUnit dans l'interface Jenkins
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('Build and Push Docker Image') {
            steps {
                script {
                    // Équivalent de docker/metadata-action (short SHA)
                    def shortSha = sh(
                        script: 'git rev-parse --short HEAD',
                        returnStdout: true
                    ).trim()

                    // Équivalent de docker/login-action avec les secrets Jenkins
                    withCredentials([usernamePassword(
                        credentialsId: DOCKER_CREDENTIALS_ID,
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )]) {
                        def fullImage = "${DOCKER_USER}/${IMAGE_REPO}"

                        sh """
                            echo "\$DOCKER_PASS" | docker login -u "\$DOCKER_USER" --password-stdin
                            docker build -t ${fullImage}:latest -t ${fullImage}:${shortSha} .
                            docker push ${fullImage}:latest
                            docker push ${fullImage}:${shortSha}
                        """
                    }
                }
            }
        }
    }

    post {
        always {
            // Nettoyage de la session Docker sur le serveur Jenkins
            sh 'docker logout || true'
        }
    }
}
