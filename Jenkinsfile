
pipeline {
    agent any

    tools {
        // JDK skonfigurowane w Jenkinsie
        jdk 'java'
    }

    environment {
        JAVA_HOME = tool 'java'
        PATH = "${JAVA_HOME}/bin;${env.PATH}"
    }

    stages {

        stage('Checkout') {
            steps {
                // Pobranie kodu z GitHub
                git branch: 'main',
                    url: 'https://github.com/TWOJ_LOGIN/app-java.git'
            }
        }

        stage('Compile') {
            steps {
                // Utworzenie katalogu na skompilowane klasy
                bat 'if not exist build\\classes mkdir build\\classes'

                // Kompilacja aplikacji Java
                bat 'javac -d build\\classes Main.java'
            }
        }

        stage('Prepare Manifest') {
            steps {
                // Utworzenie pliku manifestu
                bat 'echo Main-Class: Main> build\\classes\\MANIFEST.MF'
                bat 'echo.>> build\\classes\\MANIFEST.MF'
            }
        }

        stage('Package') {
            steps {
                // Utworzenie katalogu na plik JAR
                bat 'if not exist build\\jar mkdir build\\jar'

                // Pakowanie aplikacji do JAR
                bat 'jar cfm build\\jar\\MyApplication.jar build\\classes\\MANIFEST.MF -C build\\classes .'
            }
        }

        stage('Run') {
            steps {
                // Uruchomienie aplikacji
                bat 'java -jar build\\jar\\MyApplication.jar'
            }
        }
    }
}
