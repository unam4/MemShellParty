FROM eclipse-temurin:17-jdk
WORKDIR /app

COPY build/libs/vul-springboot3.jar /app/app.jar

EXPOSE 8080

ENTRYPOINT java $JAVA_OPTS -jar app.jar