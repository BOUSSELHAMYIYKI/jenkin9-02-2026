pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Create HTML') {
            steps {
                sh '''
                mkdir -p site
                echo "<html><body><h1>Hello from Jenkins CI/CD</h1></body></html>" > site/index.html
                '''
            }
        }

        stage('Archive HTML') {
            steps {
                archiveArtifacts artifacts: 'site/index.html', fingerprint: true
            }
        }
    }
}
