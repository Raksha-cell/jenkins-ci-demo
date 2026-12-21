
pipeline {
    agent any

    stages {
        stage('Checkout Source Code') {
            steps {
                echo 'Pulling code from Git repository...'
                checkout scm
            }
        }

       stage('Build & Execute Scripts') {
    steps {
        echo 'Running first.py...'
        bat '"C:/Users/rraju/AppData/Local/Programs/Python/Python314/python.exe" first.py'
    }
}

        stage('Code Stability Check') {
            steps {
                echo 'Verifying pipeline execution...'
                echo 'Python script executed successfully'
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Pipeline completed successfully!'
        }
        failure {
            echo 'FAILURE: Check build logs.'
        }
    }
}
