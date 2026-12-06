// Pipeline CI : backend Spring Boot + frontend Angular
//
// Prérequis côté Jenkins :
//   - Outils déclarés (Manage Jenkins > Tools) : Maven "M3", JDK "JDK21"
//   - Node.js 20+ et npm dans le PATH de l'utilisateur jenkins
//     (ou plugin NodeJS : ajouter  nodejs 'Node20'  dans le bloc tools)
//   - Plugins : SonarQube Scanner, JaCoCo
//   - Serveur SonarQube déclaré sous le nom "SonarQube" (Manage Jenkins > System),
//     avec un webhook SonarQube vers http://<jenkins>:8080/sonarqube-webhook/
//   - Docker accessible par l'utilisateur jenkins (groupe docker)
//   - MySQL sur localhost:3306 (root/root) pour les tests Maven

pipeline {
    agent any

    tools {
        maven 'M3'
        jdk 'JDK21'
    }

    options {
        timestamps()
        buildDiscarder(logRotator(numToKeepStr: '10'))
        disableConcurrentBuilds()
    }

    environment {
        SONAR_SERVER     = 'SonarQube'
        SONAR_PROJECT    = 'DevOps-AppGestionDesProjets'

        BACKEND_IMAGE    = 'appgestionprojets-backend'
        FRONTEND_IMAGE   = 'appgestionprojets-frontend'
        IMAGE_TAG        = "${env.BUILD_NUMBER}"

        // Ressources Docker éphémères du test des conteneurs (uniques par build)
        TEST_NET         = "appgp-net-${env.BUILD_NUMBER}"
        TEST_DB          = "appgp-mysql-${env.BUILD_NUMBER}"
        TEST_API         = "appgp-backend-${env.BUILD_NUMBER}"
        TEST_WEB         = "appgp-frontend-${env.BUILD_NUMBER}"
        TEST_DB_PASSWORD = 'root'   // base jetable, détruite en fin de build
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Maven') {
            steps {
                dir('backend') {
                    sh 'mvn -B clean package -DskipTests'
                }
            }
        }

        stage('Tests + JaCoCo') {
            steps {
                dir('backend') {
                    // L'agent JaCoCo est branché par le pom.xml ; le rapport est produit en phase test
                    sh 'mvn -B test'
                }
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'backend/target/surefire-reports/*.xml'
                    jacoco execPattern: 'backend/target/jacoco.exec',
                           classPattern: 'backend/target/classes',
                           sourcePattern: 'backend/src/main/java'
                    archiveArtifacts allowEmptyArchive: true, artifacts: 'backend/target/site/jacoco/**'
                }
            }
        }

        stage('Analyse SonarQube') {
            steps {
                dir('backend') {
                    withSonarQubeEnv("${SONAR_SERVER}") {
                        sh """
                            mvn -B org.sonarsource.scanner.maven:sonar-maven-plugin:sonar \
                                -Dsonar.projectKey=${SONAR_PROJECT} \
                                -Dsonar.projectName=${SONAR_PROJECT}
                        """
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                // Attend le résultat envoyé par le webhook SonarQube
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Build Angular') {
            steps {
                dir('frontend') {
                    sh 'node --version && npm --version'
                    sh 'npm ci'
                    sh 'npm run build'
                }
            }
        }

        stage('Build images Docker') {
            parallel {
                stage('Image backend') {
                    steps {
                        dir('backend') {
                            sh "docker build -t ${BACKEND_IMAGE}:${IMAGE_TAG} -t ${BACKEND_IMAGE}:latest ."
                        }
                    }
                }
                stage('Image frontend') {
                    steps {
                        dir('frontend') {
                            sh "docker build -t ${FRONTEND_IMAGE}:${IMAGE_TAG} -t ${FRONTEND_IMAGE}:latest ."
                        }
                    }
                }
            }
        }

        stage('Test des conteneurs') {
            steps {
                sh '''
                    set -eu

                    docker network create "$TEST_NET"

                    # 1. MySQL jetable sur le réseau dédié
                    docker run -d --name "$TEST_DB" --network "$TEST_NET" \
                        -e MYSQL_ROOT_PASSWORD="$TEST_DB_PASSWORD" \
                        -e MYSQL_DATABASE=test_db \
                        mysql:8.4

                    echo "Attente de MySQL..."
                    # Connexion TCP : pendant l'initialisation, MySQL n'écoute pas encore sur le réseau
                    for i in $(seq 1 60); do
                        if docker exec "$TEST_DB" mysql -h 127.0.0.1 --protocol=TCP -uroot -p"$TEST_DB_PASSWORD" -e 'SELECT 1' >/dev/null 2>&1; then
                            echo "MySQL prêt"; break
                        fi
                        [ "$i" -eq 60 ] && { echo "MySQL n'a pas démarré"; exit 1; }
                        sleep 2
                    done

                    # 2. Backend : la connexion à MySQL est surchargée par variables d'environnement
                    docker run -d --name "$TEST_API" --network "$TEST_NET" \
                        -e SPRING_DATASOURCE_URL="jdbc:mysql://$TEST_DB:3306/test_db?createDatabaseIfNotExist=true" \
                        -e SPRING_DATASOURCE_USERNAME=root \
                        -e SPRING_DATASOURCE_PASSWORD="$TEST_DB_PASSWORD" \
                        "$BACKEND_IMAGE:$IMAGE_TAG"

                    # 3. Frontend
                    docker run -d --name "$TEST_WEB" --network "$TEST_NET" "$FRONTEND_IMAGE:$IMAGE_TAG"

                    # Les requêtes passent par un conteneur curl sur le même réseau :
                    # aucun port publié sur la machine, donc pas de conflit avec Jenkins (8080) ni un backend local (8089)
                    curl_net() { docker run --rm --network "$TEST_NET" curlimages/curl:latest "$@"; }

                    echo "Attente du backend..."
                    for i in $(seq 1 45); do
                        body=$(curl_net -sf "http://$TEST_API:8089/entreprise/all" 2>/dev/null || true)
                        if echo "$body" | grep -q '^\\['; then
                            echo "Backend OK : /entreprise/all -> $body"; break
                        fi
                        [ "$i" -eq 45 ] && { echo "Le backend ne répond pas sur /entreprise/all"; exit 1; }
                        sleep 2
                    done

                    code=$(curl_net -s -o /dev/null -w '%{http_code}' "http://$TEST_WEB/")
                    [ "$code" = "200" ] || { echo "Frontend : HTTP $code"; exit 1; }
                    echo "Frontend OK : HTTP 200"
                '''
            }
            post {
                failure {
                    sh '''
                        for c in "$TEST_API" "$TEST_WEB" "$TEST_DB"; do
                            echo "===== logs $c ====="
                            docker logs --tail 100 "$c" 2>&1 || true
                        done
                    '''
                }
                always {
                    sh '''
                        docker rm -f "$TEST_API" "$TEST_WEB" "$TEST_DB" >/dev/null 2>&1 || true
                        docker network rm "$TEST_NET" >/dev/null 2>&1 || true
                    '''
                }
            }
        }
    }

    post {
        success {
            echo "Images prêtes : ${BACKEND_IMAGE}:${IMAGE_TAG} et ${FRONTEND_IMAGE}:${IMAGE_TAG}"
        }
    }
}
