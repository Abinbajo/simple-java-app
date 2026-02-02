pipeline {
    agent any

    tools {
        jdk 'jdk17'
        maven 'maven3'
    }

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/Abinbajo/simple-java-app.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Deploy & Run') {
            steps {
                sh '''
                pkill -f simple-java-app-1.0.jar || true
                cp target/simple-java-app-1.0.jar /opt/simple-java-app.jar
                nohup java -jar /opt/simple-java-app.jar > app.log 2>&1 &
                '''
            }
        }
    }
}
