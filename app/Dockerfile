# syntax=docker/dockerfile:1

# Giai đoạn build: có Gradle và JDK 17
FROM gradle:8.10.2-jdk17 AS build
WORKDIR /workspace
COPY settings.gradle build.gradle ./
COPY src ./src
RUN gradle bootJar --no-daemon

# Giai đoạn chạy: chỉ có JRE 17 và tệp jar, không có JDK/Gradle/mã nguồn
FROM eclipse-temurin:17-jre-alpine
RUN addgroup -S shop && adduser -S -G shop shop
WORKDIR /app
COPY --from=build --chown=shop:shop /workspace/build/libs/shoplite.jar /app/shoplite.jar
USER shop
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/shoplite.jar"]
