pipeline {
    agent any
    triggers { pollSCM('H/2 * * * *') }
    environment {
        IMAGE = "olfakourchide/back-app:${env.BUILD_NUMBER}"
        FRONT = "olfakourchide/frontend:${env.BUILD_NUMBER}"
    }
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
        stage('SonarQube') {
            steps {
                dir('backend') {
                    withSonarQubeEnv('sonarqube') {
                        sh './mvnw org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.projectKey=back-app -Dsonar.projectName=back-app'
                    }
                }
            }
        }
        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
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
        stage('Build Docker Images') {
            steps {
                dir('backend') { sh 'docker build -t $IMAGE .' }
                dir('frontend') { sh 'docker build -t $FRONT .' }
            }
        }
        stage('Push DockerHub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh 'echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin'
                    sh 'docker push $IMAGE'
                    sh 'docker push $FRONT'
                }
            }
        }
        stage('Deploy Kubernetes') {
            steps {
                sh 'kubectl set image deployment/backend backend=$IMAGE -n devops'
                sh 'kubectl set image deployment/frontend "*=$FRONT" -n devops'
                sh 'kubectl rollout status deployment/backend -n devops --timeout=600s'
                sh 'kubectl rollout status deployment/frontend -n devops --timeout=300s'
            }
        }
    }
}
