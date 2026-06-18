FROM maven:3.9.9-eclipse-temurin-17 AS build

WORKDIR /app

COPY pom.xml .

RUN mvn -q -DskipTests dependency:go-offline

COPY src ./src

RUN mvn -q -DskipTests package



FROM eclipse-temurin:17-jre

WORKDIR /opt/app

COPY --from=build /app/target/card-ops-producer-*.jar app.jar

EXPOSE 8085

ENTRYPOINT ["sh","-c","java $JAVA_OPTS -jar app.jar"]