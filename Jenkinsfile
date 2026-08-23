pipeline {

    agent any

    environment {
        // Maven
        MAVEN_HOME = tool 'Maven'

        // Nexus
        NEXUS_URL = 'http://65.0.81.124:8081/#browse/browse:maven-releases'
        NEXUS_REPOSITORY = 'maven-releases'

        // Application
        APP_NAME = 'java-maven-demo'
        APP_VERSION = '1.0-SNAPSHOT'
        JAR_FILE = 'target/java-maven-demo-1.0-SNAPSHOT.jar'

        // EC2
        EC2_HOST = '65.0.81.124'
        EC2_USER = 'ubuntu'
        DEPLOY_DIR = '/home/ubuntu/java-app'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out source code from GitHub...'

                git branch: 'main',
                    credentialsId: 'github-ssh',
                    url: 'git@github.com:saikrishnabandi806-pixel/java-maven-demo.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Building Maven project...'

                sh '''
                    mvn clean compile
                '''
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests...'

                sh '''
                    mvn test
                '''
            }
        }

        stage('Package') {
            steps {
                echo 'Creating JAR package...'

                sh '''
                    mvn package -DskipTests
                '''

                sh '''
                    ls -lh target/
                '''
            }
        }

        stage('Upload to Nexus') {
            steps {
                echo 'Uploading JAR to Nexus...'

                withCredentials([
                    usernamePassword(
                        credentialsId: '7c0aa2cc-54cc-4022-93c0-12ecc2825726',
                        usernameVariable: 'admin',
                        passwordVariable: 'Bandi@321'
                    )
                ]) {

                    sh '''
                        mvn deploy:deploy-file \
                            -DgroupId=com.example \
                            -DartifactId=java-maven-demo \
                            -Dversion=1.0-SNAPSHOT \
                            -Dpackaging=jar \
                            -Dfile=target/java-maven-demo-1.0-SNAPSHOT.jar \
                            -DrepositoryId=nexus \
                            -Durl=${NEXUS_URL}/repository/${NEXUS_REPOSITORY}/ \
                            -DgeneratePom=true \
                            -Dusername=${NEXUS_USER} \
                            -Dpassword=${NEXUS_PASSWORD}
                    '''
                }
            }
        }

        stage('Deploy to EC2') {
            steps {
                echo 'Deploying application to EC2...'

                withCredentials([
                    sshUserPrivateKey(
                        credentialsId: 'ssh',
                        keyFileVariable: 'EC2_KEY',
                        usernameVariable: 'EC2_USERNAME'
                    )
                ]) {

                    sh '''
                        chmod 600 "$EC2_KEY"

                        ssh -o StrictHostKeyChecking=no \
                            -i "$EC2_KEY" \
                            "$EC2_USERNAME@$EC2_HOST" \
                            "mkdir -p $DEPLOY_DIR"

                        scp -o StrictHostKeyChecking=no \
                            -i "$EC2_KEY" \
                            "$JAR_FILE" \
                            "$EC2_USERNAME@$EC2_HOST:$DEPLOY_DIR/"

                        ssh -o StrictHostKeyChecking=no \
                            -i "$EC2_KEY" \
                            "$EC2_USERNAME@$EC2_HOST" \
                            "pkill -f '$APP_NAME' || true"

                        ssh -o StrictHostKeyChecking=no \
                            -i "$EC2_KEY" \
                            "$EC2_USERNAME@$EC2_HOST" \
                            "nohup java -jar $DEPLOY_DIR/$APP_NAME-1.0-SNAPSHOT.jar > $DEPLOY_DIR/app.log 2>&1 &"

                        echo "Application deployed successfully!"
                    '''
                }
            }
        }
    }

    post {

        success {
            echo '========================================'
            echo 'CI/CD PIPELINE SUCCESSFUL'
            echo '========================================'
        }

        failure {
            echo '========================================'
            echo 'CI/CD PIPELINE FAILED'
            echo '========================================'
        }
    }
}
