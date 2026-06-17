pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                sh 'docker build -t myapp .'
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker rm -f mycontainer || true'
                sh 'docker run -d -p 8081:80 --name mycontainer myapp'
            }
        }

    }
}
