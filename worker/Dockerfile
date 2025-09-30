FROM maven:3.9.6-eclipse-temurin-21-alpine as builder
WORKDIR /app
COPY . .
#je copie les element de worker dans l'image
RUN mvn dependency:resolve
#utilise le fichier pour installer les dependances
RUN mvn package

FROM  eclipse-temurin:21-jre-alpine
WORKDIR /app
COPY  --from=builder /app/target/worker-jar-with-dependencies.jar .
CMD ["java", "-jar", "worker-jar-with-dependencies.jar"]
