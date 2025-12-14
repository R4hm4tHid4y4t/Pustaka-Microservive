FROM eclipse-temurin:17-jdk

RUN apt-get update && apt-get install -y wget && rm -rf /var/lib/apt/lists/*

WORKDIR /app

COPY pom.xml .
COPY .mvn .mvn
COPY mvnw .

RUN ./mvnw dependency:go-offline

COPY src ./src

RUN ./mvnw clean package -DskipTests

EXPOSE 8086

CMD ["java", "-jar", "target/rabbitmq-pengembalian-service-0.0.1-SNAPSHOT.jar"]