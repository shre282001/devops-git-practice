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
                    if [ ! -f MISSING.md ]; then
                        echo "MISSING.md is missing from the repository root."
                        exit 1
                    fi
                    echo "README.md exists"
                '''
            }
        }
    }
}
