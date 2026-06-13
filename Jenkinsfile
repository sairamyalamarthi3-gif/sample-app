@Library('my-shared-lib') _

pipeline {

    agent any

    stages {

        stage('Hello') {
            steps {
                hello()
            }
        }

        stage('Build') {
            steps {
                buildApp()
            }
        }

        stage('Deploy') {
            steps {
                deployApp('DEV')
            }
        }
    }
}
