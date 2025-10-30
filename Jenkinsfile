pipeline {
    agent none

    stages {
        stage('Compile on Slave 1') {
            agent { label 'compile-node' }
            steps {
                echo 'Compiling Maven project on compile-node...'
                bat 'mvn clean compile'
            }
        }

        stage('Test on Slave 2') {
            agent { label 'test-node' }
            steps {
                echo 'Running Maven tests on test-node...'
                bat 'mvn test'
            }
        }
    }

    post {
        success {
            echo '✅ Build and Test completed successfully!'
        }
        failure {
            echo '❌ Pipeline failed!'
        }
    }
}
