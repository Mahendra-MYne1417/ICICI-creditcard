
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'master',
                    url: 'https://github.com/Mahendra-MYne1417/ICICI-creditcard.git'
            }
        }

        stage('Build') {
            steps {
                sh '/var/lib/jenkins/tools/hudson.tasks.Maven_MavenInstallation/maven3.10.2/bin/mvn clean install'
            }
        }

        stage('Deploy') {
            steps {
                sh 'cp -f target/creditcard.war /opt/tomcat9/webapps/'
            }
        }
    }
}
