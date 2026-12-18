pipeline {
    agent any
    triggers { pollSCM('H/2 * * * *') }   // checks GitHub every 2 min for new commits
    stages {
        stage('Build') {
            steps { echo 'Build: compile and package the code using Maven' }
        }
        stage('Unit and Integration Tests') {
            steps { echo 'Tests: run unit tests with JUnit and integration tests with Selenium' }
        }
        stage('Code Analysis') {
            steps { echo 'Code Analysis: analyse code quality using SonarQube' }
        }
        stage('Security Scan') {
            steps { echo 'Security Scan: scan for vulnerabilities using OWASP Dependency-Check' }
        }
        stage('Deploy to Staging') {
            steps { echo 'Deploy: deploy the application to staging server (AWS EC2) using AWS CodeDeploy' }
        }
        stage('Integration Tests on Staging') {
            steps { echo 'Staging Tests: run integration tests on staging using Postman/Newman' }
        }
        stage('Deploy to Production') {
            steps { echo 'Deploy: deploy the application to production server (AWS EC2) using AWS CodeDeploy' }
        }
    }
}
