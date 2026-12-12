
pipeline {
    agent any

    tools {
        // JDK skonfigurowane w Jenkinsie
        jdk 'Java 21'
    }

    environment {
        JAVA_HOME = tool 'Java 21'
        PATH = "${JAVA_HOME}/bin:${env.PATH}"
    }

    stages {

        stage('Checkout') {
            steps {
                // Pobranie kodu z repozytorium GitHub
                git branch: 'main',
                    url: 'https://github.com/PWinczewski/app-java.git'
            }
        }

        stage('Compile') {
            steps {
                // Utworzenie katalogu na skompilowane klasy
                sh 'mkdir -p build/classes'

                // Kompilacja aplikacji Java
                sh 'javac -d build/classes Main.java'
            }
        }

        stage('Prepare Manifest') {
            steps {
                // Przygotowanie manifestu JAR
                sh '''
                    echo "Main-Class: Main" > build/classes/MANIFEST.MF
                    echo "" >> build/classes/MANIFEST.MF
                '''
            }
        }

        stage('Package') {
            steps {
                // Utworzenie katalogu na plik JAR
                sh 'mkdir -p build/jar'

                // Pakowanie aplikacji do pliku JAR
                sh '''
                    jar cfm build/jar/MyApplication.jar \
                    build/classes/MANIFEST.MF \
                    -C build/classes .
                '''
            }
        }

        stage('Run') {
            steps {
                // Uruchomienie aplikacji Java
                sh 'java -jar build/jar/MyApplication.jar'
            }
        }
    }
}
