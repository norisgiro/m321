# Java Docker Compose Project

This project contains two simple Java applications, Service A and Service B, which print "Hello World" messages to the console. Both applications are containerized using Docker and can be managed with Docker Compose.

## Project Structure

```
java-docker-compose
├── service-a
│   ├── src
│   │   └── main
│   │       └── java
│   │           └── HelloWorldA.java
│   ├── Dockerfile
│   └── pom.xml
├── service-b
│   ├── src
│   │   └── main
│   │       └── java
│   │           └── HelloWorldB.java
│   ├── Dockerfile
│   └── pom.xml
├── docker-compose.yml
└── README.md
```

## Prerequisites

- Docker
- Docker Compose

## Building the Applications

To build the Docker images for both services, navigate to the project root directory and run:

```
docker-compose build
```

## Running the Applications

To start both services, use the following command:

```
docker-compose up
```

This will start both Service A and Service B. You should see the output from both applications in the console.

## Stopping the Applications

To stop the running services, press `Ctrl+C` in the terminal where the services are running. Alternatively, you can run:

```
docker-compose down
```

## Accessing the Services

Both services will run in their respective containers. You can check the logs to see the output from each service. 

- Service A will print: "Hello World from Service A!"
- Service B will print: "Hello World from Service B!"