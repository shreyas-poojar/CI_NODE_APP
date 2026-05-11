pipeline {
    agent any

    stages {

        stage('clone') {
            steps {
                git branch : 'main', url : 'https://github.com/shreyas-poojar/CI_NODE_APP.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'npm install'
            }
        }

        stage('Run Tests') {
            steps {
                bat 'npm test'
            }
        }

        stage('Run Application') {
            steps {
                bat 'npm start'
            }
        }
    }
}