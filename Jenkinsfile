pipeline {
    agent any

    options {
        timeout(time: 30, unit: 'MINUTES')
        disableConcurrentBuilds()
        ansiColor('xterm')
    }

    environment {
        appVersion = ''
        nexusUrl = 'nexus.jpaws10s.online:8081'
        username = 'prashanth3010'
        password = 'Bunny@3010'
    }

    stages {

        stage('Read Version') {
            steps {
                script {
                    def packageJson = readJSON file: 'package.json'
                    appVersion = packageJson.version
                    echo "Application version: ${appVersion}"
                }
            }
        }

        stage('Install Dependencies') {
            steps {
                sh """
                npm install
                ls -ltr
                echo "Application version: ${appVersion}"
                """
            }
        }

        stage('Build Zip') {
            steps {
                sh """
                zip -q -r backend-${appVersion}.zip * -x Jenkinsfile -x backend-${appVersion}.zip
                ls -ltr
                """
            }
        }

        stage('Build Docker') {
            steps {
                sh """
                docker login -u ${username} --password=${password}
                docker build -t ${username}/backend:${appVersion} .
                docker push ${username}/backend:${appVersion}
                """
            }
        }

        stage('Helm Lint & Dry Run') {
            steps {
                sh """
                cd helm
                helm lint .
                helm upgrade --install --dry-run --debug backend .
                """
            }
        }

        stage('Deploy') {
            steps {
                sh """
                aws eks update-kubeconfig --region us-east-1 --name expense-1
                cd helm
                sed -i 's/IMAGE_VERSION/${appVersion}/g' values.yaml
                helm upgrade --install backend .
                """
            }
        }
    }

    post {
        always {
            echo 'Pipeline finished!'
            deleteDir()
        }
        success {
            echo 'Pipeline succeeded ✅'
        }
        failure {
            echo 'Pipeline failed ❌'
        }
    }
}
