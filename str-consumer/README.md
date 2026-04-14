# Str-Consumer: Spring Boot Kafka String Consumer

[![Maven Central](https://img.shields.io/maven-central/v/com.erness.kafka/str-consumer.svg)](https://central.sonatype.com/artifact/com.erness.kafka/str-consumer)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.0.5-green.svg)](https://spring.io/projects/spring-boot)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Docker](https://img.shields.io/badge/Docker-Ready-blue.svg)](https://hub.docker.com/)

## Overview

**str-consumer** is a Spring Boot application designed to consume string messages from Apache Kafka topics. It demonstrates partitioned Kafka consumption with custom configuration for string serialization/deserialization and message validation.

### Key Features
- Consumes from `str-topic` on partitions `0` and `1` (consumer group `group-1`).
- Additional validated listener for `str-topic` (group `group-2` with custom container factory).
- Configurable Kafka bootstrap servers and server port.
- Includes unit tests with Embedded Kafka.
- Ready for Docker deployment.
- Uses Lombok for concise code.

## Tech Stack
- **Spring Boot**: 4.0.5
- **Java**: 17
- **Apache Kafka Client**: via `spring-boot-starter-kafka`
- **Build Tool**: Maven
- **Web**: Spring WebMVC (for potential REST endpoints)
- **Containerization**: Docker (JDK 21 base image)
- **Testing**: JUnit, Embedded Kafka

## Prerequisites
- Java 17+ and Maven 3.6+
- Docker and Docker Compose (for containerized deployment)
- Apache Kafka cluster (e.g., localhost:29092 or Dockerized)

## Quick Start

### Local Development
1. Clone the repo:
   ```
   git clone <repo-url>
   cd str-consumer
   ```
2. Build the project:
   ```
   mvn clean package
   ```
3. Run the application:
   ```
   java -jar target/str-consumer-0.0.1-SNAPSHOT.jar
   ```
   - Default port: `8100`
   - Kafka: `localhost:29092`

### Docker
1. Build the Docker image:
   ```
   docker build -t str-consumer:latest .
   ```
2. Run the container (adjust Kafka host):
   ```
   docker run -p 8100:8100 \
     -e KAFKA_HOST=host.docker.internal \
     str-consumer:latest
   ```

## Building and Publishing to DockerHub

1. **Build the JAR**:
   ```
   mvn clean package -DskipTests
   ```

2. **Build Docker Image** (replace `yourusername` with your DockerHub username):
   ```
   docker build -t yourusername/str-consumer:latest .
   ```

3. **Test Locally**:
   ```
   docker run -p 8100:8100 \
     --name str-consumer-test \
     -e KAFKA_HOST=localhost:29092 \
     yourusername/str-consumer:latest
   ```

4. **Login to DockerHub**:
   ```
   docker login
   ```

5. **Tag and Push** (for versioned releases, update `pom.xml` version first):
   ```
   docker tag yourusername/str-consumer:latest yourusername/str-consumer:0.0.1-SNAPSHOT
   docker push yourusername/str-consumer:latest
   docker push yourusername/str-consumer:0.0.1-SNAPSHOT
   ```

**Note**: Dockerfile uses `eclipse-temurin:21-jdk` base. For strict Java 17 alignment, update to `eclipse-temurin:17-jdk`.

## Configuration

Key properties in `src/main/resources/application.properties`:
```
spring.application.name=str-consumer
server.port=${PORT:8100}
spring.kafka.consumer.bootstrap-servers=${KAFKA_HOST:localhost:29092}
```
Override via env vars: `KAFKA_HOST`, `PORT`.

### Kafka Listeners
- Partitioned: `@KafkaListener` on `str-topic` partitions 0/1.
- Validated: Custom `validMessageContainerFactory` with interceptor.

## Running Tests
```
mvn test
```
Uses `spring-boot-starter-kafka-test` and `@EmbeddedKafka`.

## Project Structure
```
str-consumer/
├── Dockerfile
├── pom.xml
├── mvnw
├── src/
│   ├── main/
│   │   ├── java/com/erness/kafka/str_consumer/
│   │   │   ├── StrConsumerApplication.java
│   │   │   ├── config/StringConsumerConfig.java
│   │   │   └── listeners/StrConsumerListener.java
│   │   └── resources/application.properties
│   └── test/...
└── target/
```

## Troubleshooting
- **Kafka Connection**: Verify `KAFKA_HOST` resolves to broker (use `host.docker.internal` in Docker).
- **Java Version Mismatch**: Ensure JDK 17+ for build, image runs on 21 (compatible).
- **No Messages**: Check topic `str-topic` has data; logs use Log4j2/SLF4J.
- **Maven Issues**: Run `mvnw clean compile`.

## Contributing
Fork, branch, PR. Update version in `pom.xml` for releases.

## License
MIT License (add `LICENSE` file).

---

Built with ❤️ using Spring Boot & Kafka.
