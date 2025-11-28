FROM eclipse-temurin:17-jdk-alpine
WORKDIR /app
COPY src/main/java/com/example/HelloWorldA.java com/example/
RUN javac com/example/HelloWorldA.java
EXPOSE 8080
ENTRYPOINT ["java", "-cp", ".", "com.example.HelloWorldA"]