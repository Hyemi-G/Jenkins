pipeline {
    agent any
    stages {
        stage('Git Test') {
            steps {
                echo 'Hello! This code is from Git Repository.'
            }
        }
        stage('System Check') {
            steps {
                // 윈도우 환경이면 bat, 리눅스/맥이면 sh
                bat 'git --version'
                echo "Build Number: ${env.BUILD_NUMBER}"
            }
        }
    }
}
