pipeline {
    agent any

    stages {

        stage('Environment Check') {
            steps {
                sh '''
                    echo "===== NODE ====="
                    node --version

                    echo "===== NPM ====="
                    npm --version

                    echo "===== NODE PATH ====="
                    which node

                    echo "===== NPM PATH ====="
                    which npm
                '''
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('Test') {
            steps {
                sh 'npm test'
            }
        }
    }

    post {
        success {
            echo 'Node.js CI Pipeline completed successfully!'
        }

        failure {
            echo 'Node.js CI Pipeline failed!'
        }
    }
}
