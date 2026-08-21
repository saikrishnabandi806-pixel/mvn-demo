pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                git branch: 'main',
                    url: 'git@github.com:saikrishnabandi806-pixel/mvn-demo.git'

                sh 'mvn clean test package'
            }
        }

        stage('Archive') {
            steps {
                archiveArtifacts artifacts: 'target/*.jar'
            }
        }
    }
}
