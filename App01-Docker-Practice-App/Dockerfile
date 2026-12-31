FROM eclipse-temurin:21-jre

LABEL authors="Akshay"

WORKDIR /app

COPY target/App01-Docker-Practice-App-0.0.1-SNAPSHOT.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar","app.jar"]