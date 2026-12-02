pipeline {
    agent any
    tools {
        maven 'M3'
        jdk 'jdk21'
    }
    options {
        skipStagesAfterUnstable()
    }
    stages {
        stage('Build') {
            steps {
                bat 'mvn clean compile -Djava.version=21'
            }
        }
        stage('Scan SonarQube') {
            steps {
                withSonarQubeEnv(installationName: 'SonarQube') {
                    bat 'mvn clean install sonar:sonar -Djava.version=21'
                }
            }
        }
        stage('Test') {
            steps {
                bat 'mvn -Dmaven.test.failure.ignore=true clean install -Djava.version=21'
            }
        }
        stage('Deploy') {
            steps {
                echo "Deployment application"
            }
        }
    }
}