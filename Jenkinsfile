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
                echo 'Ejecutando pruebas unitarias...'
                sh 'pip install --break-system-packages -r requirements.txt || true'
                sh 'python3 -m unittest test_app.py'
            }
        }
        stage('Analyze') {
            steps {
                echo 'Ejecutando analisis estatico con SonarQube...'
                withSonarQubeEnv('SonarQube') {
                    sh "${SCANNER_HOME}/bin/sonar-scanner -Dsonar.projectKey=app-vulnerable -Dsonar.sources=. -Dsonar.python.version=3"
                }
            }
        }
        stage('Security Test') {
            steps {
                echo 'Ejecutando OWASP Dependency-Check...'
                dependencyCheck additionalArguments: '--scan . --format ALL', odcInstallation: 'DependencyCheck'
                echo 'Ejecutando OWASP ZAP contra la app desplegada...'
                sh 'docker run --rm --network devsecops-net -v $(pwd):/zap/wrk/:rw ghcr.io/zaproxy/zaproxy:stable zap-baseline.py -t http://app-vulnerable:5000/hello?name=TEST -r zap_report.html || true'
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
