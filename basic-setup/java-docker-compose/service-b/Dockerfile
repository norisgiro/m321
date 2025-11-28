FROM eclipse-temurin:17-jdk-alpine
WORKDIR /app
COPY src/main/java/com/example/HelloWorldB.java com/example/
RUN javac com/example/HelloWorldB.java
EXPOSE 8080
ENTRYPOINT ["java", "-cp", ".", "com.example.HelloWorldB"]