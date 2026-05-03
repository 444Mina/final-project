pipeline {
    agent any
    
    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/444Mina/final-project.git'
            }
        }
        
        stage('Build JAR') {
            steps {
                sh './mvnw clean install -DskipTests'
            }
        }
        
        stage('Push to Nexus') {
            steps {
                sh 'mvn deploy'
            }
        }
        
        stage('Deploy to K8s') {
            steps {
                sh 'kubectl apply -f /root/k8s-files/springboot-deployment.yaml'
            }
        }
    }
}
