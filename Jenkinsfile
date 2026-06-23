pipeline {
    agent any

    environment {
        ACR_NAME = "sarthakacr29122026"
        RESOURCE_GROUP = "jenkins-rg"
        CONTAINER_NAME = "pythonapp"
        IMAGE_NAME = "pythonapp"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Unit Tests') {
            steps {
                sh 'python3 -m unittest test_app.py'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t pythonapp:v1 .'
            }
        }

        stage('Login ACR') {
            steps {
                sh 'az acr login --name $ACR_NAME'
            }
        }

        stage('Tag Image') {
            steps {
                sh 'docker tag pythonapp:v1 $ACR_NAME.azurecr.io/pythonapp:v1'
            }
        }

        stage('Push Image') {
            steps {
                sh 'docker push $ACR_NAME.azurecr.io/pythonapp:v1'
            }
        }

        stage('Deploy ACI') {
            steps {
                sh '''
                az container restart \
                --resource-group $RESOURCE_GROUP \
                --name $CONTAINER_NAME
                '''
            }
        }
    }
}
