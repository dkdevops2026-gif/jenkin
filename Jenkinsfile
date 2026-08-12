pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/dkdevops2026-gif/jenkin.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Building website...'
                sh 'ls -la'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing website...'

                sh '''
                    test -f index.html
                    grep -q "<html" index.html
                '''
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying website...'

                sh '''
                    sudo rm -rf /var/www/html/*
                    sudo cp -r ./* /var/www/html/
                    sudo systemctl reload nginx
                '''
            }
        }

        stage('Verify') {
            steps {
                echo 'Verifying deployment...'

                sh '''
                    curl -I http://localhost
                    curl -s http://localhost | grep -q "Jenkins"
                '''
            }
        }
    }
}
