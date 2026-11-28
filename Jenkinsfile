pipeline {
    agent any
    environment {
        SCANNER_HOME = tool 'SonarQubeScanner'
    }
    stages {
        stage('Build') {
            steps {
                echo 'Compilando y verificando sintaxis...'
                sh 'python3 -m py_compile app.py'
            }
        }
        stage('Test') {
            steps {
                echo 'Instalando dependencias y ejecutando pruebas unitarias...'
                sh '''
                    rm -rf venv
                    python3 -m venv venv
                    ./venv/bin/pip install Flask==2.0.1 Werkzeug==2.0.1
                    ./venv/bin/python -m unittest test_app.py
                '''
            }
        }
        stage('Analyze') {
            steps {
                echo 'Ejecutando analisis estatico con SonarQube...'
                withSonarQubeEnv('SonarQube') {
                    sh "${SCANNER_HOME}/bin/sonar-scanner -Dsonar.projectKey=app-vulnerable -Dsonar.sources=. -Dsonar.exclusions=venv/** -Dsonar.python.version=3"
                }
            }
        }
        stage('Security Test') {
            steps {
                echo 'Ejecutando OWASP Dependency-Check...'
                dependencyCheck additionalArguments: '--scan requirements.txt --format ALL --nvdApiKey 80C22182-B38D-4CC6-9C4B-92105FC455CF', odcInstallation: 'DependencyCheck'
                dependencyCheckPublisher pattern: 'dependency-check-report.xml'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Verificando despliegue activo en http://app-vulnerable:5000...'
                sh 'curl -s "http://app-vulnerable:5000/hello?name=Produccion"'
            }
        }
    }
}
