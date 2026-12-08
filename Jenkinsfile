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

        stage('Check README') {
            steps {
                sh '''
                    if [ ! -f README.md ]; then
                        echo "README.md is missing from the repository root."
                        exit 1
                    fi
                    echo "README.md exists"
                '''
            }
        }
    }
}
