# Build Stage
FROM maven:3.9.6-eclipse-temurin-21-alpine AS build
WORKDIR /app
COPY pom.xml .
RUN mvn dependency:go-offline -B
COPY src ./src
RUN mvn package -DskipTests -B

# Run Stage
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
COPY --from=build /app/target/smartinsure-backend-1.0.0.jar app.jar

# Setup directory for file uploads
RUN mkdir -p /app/uploads && chmod 777 /app/uploads

EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
