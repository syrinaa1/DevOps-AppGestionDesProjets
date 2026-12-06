# Image du backend Spring Boot.
# Le jar est construit avant par Maven (mvn package) : l'image ne fait que l'embarquer.
FROM eclipse-temurin:17-jre

WORKDIR /app

# Utilisateur non-root
RUN groupadd --system app && useradd --system --gid app --no-create-home app

COPY target/backend-*.jar app.jar

USER app

EXPOSE 8089

# La connexion MySQL se surcharge au lancement, par exemple :
#   -e SPRING_DATASOURCE_URL=jdbc:mysql://mysql:3306/test_db?createDatabaseIfNotExist=true
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
