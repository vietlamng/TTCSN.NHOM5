# ---------- Giai đoạn 1: build file jar ----------
FROM maven:3.9-eclipse-temurin-17 AS build
WORKDIR /app
COPY pom.xml .
RUN mvn -B -q dependency:go-offline
COPY src ./src
RUN mvn -B -q clean package -DskipTests

# ---------- Giai đoạn 2: chạy ứng dụng ----------
FROM eclipse-temurin:17-jre
WORKDIR /app
COPY --from=build /app/target/HLPTT-0.0.1-SNAPSHOT.jar app.jar
EXPOSE 8081
ENTRYPOINT ["java", "-jar", "app.jar"]
