# String Producer for Kafka

A Spring Boot application that produces strings to Kafka topics via a REST API endpoint.

## Features
- Kafka producer configuration
- REST controller for sending strings to Kafka (`POST /produce`)
- Maven-based build

## Prerequisites
- Docker & Docker CLI
- Maven 3.8+
- DockerHub account (create at [hub.docker.com](https://hub.docker.com))

## Build the JAR
```bash
mvn clean package
```
This creates `target/str-producer-0.0.1-SNAPSHOT.jar`.

## Build Docker Image
```bash
docker build -t yourusername/str-producer:latest .
```
Replace `yourusername` with your DockerHub username.

**Notes**: 
- Dockerfile uses Eclipse Temurin JDK 21.
- Copies `target/*.jar` as `app.jar`.

## Push to DockerHub
1. Login:
   ```bash
   docker login
   ```
2. Push:
   ```bash
   docker push yourusername/str-producer:latest
   ```

## Run Locally
```bash
docker run -p 8080:8080 \
  -e SPRING_KAFKA_BOOTSTRAP-SERVERS=localhost:9092 \
  yourusername/str-producer:latest
```
Adjust Kafka bootstrap servers and other env vars (see `src/main/resources/application.properties`).

## Usage
Send strings to Kafka:
```bash
curl -X POST http://localhost:8080/produce \
  -H 'Content-Type: application/json' \
  -d '{"topic": "test", "message": "hello kafka"}'
```

## Configuration
- Kafka settings: `application.properties`
- Topics created automatically via `KafkaAdminConfig`.

## Troubleshooting
- Ensure Kafka cluster accessible.
- Check logs: `docker logs <container-id>`
- Java version: App compiled for Java 17, runtime JDK 21 (compatible).

## License
This project is open source.
