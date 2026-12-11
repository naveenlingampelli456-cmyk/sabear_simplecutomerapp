pipeline {

    agent any

    tools {
        maven 'MVN_HOME'
    }

    environment {
        SONAR_SERVER = 'SonarQube-Server'

        NEXUS_URL = 'http://44.212.1.131:8081/'
        NEXUS_REPO = 'maven-releases'

        GROUP_ID = 'com.javatpoint'
        ARTIFACT_ID = 'SimpleCustomerApp'
        APP_VERSION = 'YOUR_POM_VERSION'

        WAR_FILE = 'target/SimpleCustomerApp-1.0-SNAPSHOT.war'

        TOMCAT_USER = 'deployuser'
        TOMCAT_HOST = '172.31.40.154'
        TOMCAT_PATH = '/opt/tomcat/webapps/YOUR_APPLICATION.war'
    }

    stages {

        stage('Git Clone') {
            steps {
                git branch: 'feature-1.1',
                    url: 'https://github.com/naveenlingampelli456-cmyk/sabear_simplecutomerapp.git'

                echo 'Source code cloned successfully'
            }
        }

        stage('Maven Compilation') {
            steps {
                 sh 'mvn clean package -DBUILD_NUMBER=${BUILD_NUMBER}'

                 sh 'ls -lh target/SimpleCustomerApp-1.0-SNAPSHOT.war'

                 archiveArtifacts artifacts: 'target/*.war',
                         fingerprint: true
                }
        }

        stage('SonarQube Integration') {
            steps {
                  withSonarQubeEnv('SonarQube-Server') {
                sh '''
                mvn org.sonarsource.scanner.maven:sonar-maven-plugin:5.9.0.7382:sonar \
                -Dsonar.projectKey=sabear_simplecutomerapp \
                -Dsonar.projectName=sabear_simplecutomerapp
                '''
                 }
            }
        }

        stage('Nexus Artifactory') {
            steps {
                nexusArtifactUploader(
                    nexusVersion: 'nexus3',
                    protocol: 'http',
                    nexusUrl: "${NEXUS_URL}",
                    groupId: "${GROUP_ID}",
                    version: "${env.BUILD_NUMBER}-SNAPSHOT",
                    repository: 'maven-snapshots',
                    credentialsId: 'nexus-credentials',
                    artifacts: [[
                        artifactId: "${ARTIFACT_ID}",
                        classifier: '',
                        file: "${WAR_FILE}",
                        type: 'war'
                    ]]
                )

                echo 'Artifact uploaded to Nexus'
            }
        }

        stage('Slack Notification') {
            steps {
                slackSend(
                    channel: 'jenkins-alerts',
                    color: 'good',
                    message: "Build SUCCESS: ${env.JOB_NAME} - Build #${env.BUILD_NUMBER}"
                )
            }
        }

        stage('Deploy On Tomcat') {
            steps {
                sshagent(credentials: ['tomcat-ssh-key']) {
                    sh """
                        scp ${WAR_FILE} \
                        ${TOMCAT_USER}@${TOMCAT_HOST}:${TOMCAT_PATH}
                    """
                }

                echo 'Application deployed to Tomcat'
            }
        }
    }

    post {
        success {
            slackSend(
                color: 'good',
                message: "Pipeline SUCCESS: ${env.JOB_NAME} #${env.BUILD_NUMBER}"
            )
        }

        failure {
            slackSend(
                color: 'danger',
                message: "Pipeline FAILED: ${env.JOB_NAME} #${env.BUILD_NUMBER}"
            )
        }

        always {
            echo 'Pipeline execution completed'
            deleteDir()
        }
    }
}

