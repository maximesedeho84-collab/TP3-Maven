pipeline {
    agent any

    tools {
        maven 'Maven-3'
    }

    stages {
        stage('Build') {
            steps {
                sh 'mvn clean compile'
            }
        }

        stage('Info') {
    steps {
        echo "Pipeline déclenché automatiquement !"
    }
}


        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }
    }
}
