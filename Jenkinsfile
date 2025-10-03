pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/<YOUR_USERNAME>/hello-python.git'
            }
        }

        stage('Install & Run Tests') {
            steps {
                sh '''
                  python3 -m pip install --upgrade pip
                  pip3 install -r requirements.txt
                  pytest -q
                '''
            }
        }
    }
}
