pipeline {
    agent any
    stages {
        stage('Checkout SCM') {
            steps { checkout scm }
        }
        stage('Build Backend') {
            steps { dir('backend') { sh 'sed -i "s/\\r$//" mvnw && chmod +x mvnw && ./mvnw clean package -DskipTests' } }
        }
        stage('Tests Backend') {
            steps { dir('backend') { sh './mvnw test' } }
            post {
                always { junit allowEmptyResults: true, testResults: 'backend/target/surefire-reports/*.xml' }
            }
        }
        stage('Build Frontend') {
            steps {
                dir('frontend') {
                    sh 'npm install'
                    sh 'npx ng build'
                }
            }
        }
        stage('Livrable') {
            steps { archiveArtifacts artifacts: 'backend/target/*.jar, frontend/dist/**', allowEmptyArchive: true }
        }
    }
}