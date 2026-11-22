pipeline {
    agent any
    stages {
        stage('Checkout SCM') {
            steps { checkout scm }
        }
        stage('Build Backend') {
            steps { dir('backend') { bat 'mvn clean package -DskipTests' } }
        }
        stage('Tests Backend') {
            steps { dir('backend') { bat 'mvn test' } }
            post {
                always { junit allowEmptyResults: true, testResults: 'backend/target/surefire-reports/*.xml' }
            }
        }
        stage('Build Frontend') {
            steps {
                dir('frontend') {
                    bat 'npm install'
                    bat 'npx ng build'
                }
            }
        }
        stage('Livrable') {
            steps { archiveArtifacts artifacts: 'backend/target/*.jar, frontend/dist/**', allowEmptyArchive: true }
        }
    }
}