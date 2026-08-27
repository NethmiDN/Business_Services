# Business Service

This repository contains a set of Spring Boot microservices that power the backend of a memory-focused application. The services are organized as Git submodules and work together to handle user data, media uploads, and event-related content.

## Overview

The project is split into three independent services:

| Service | Purpose | Main Technologies |
| --- | --- | --- |
| `User_Service` | Handles user accounts, favorites, and related user data | Spring Boot, Spring Data JPA, MySQL |
| `Event_Service` | Manages event-related content such as blogs, reviews, and destinations | Spring Boot, Spring Data MongoDB |
| `Media_Service` | Stores and manages photo metadata and uploaded media assets | Spring Boot, Spring Data JPA, MySQL, Google Cloud Storage |

## Architecture

The services are designed as a microservice ecosystem:

- Each service is a standalone Spring Boot application.
- Services register with a discovery service through Spring Cloud Netflix Eureka.
- Configuration is loaded from a Spring Cloud Config Server (`http://localhost:8888` by default).
- The services are independent, making the system easier to scale and maintain.

## Tech Stack

- Java 21
- Spring Boot 3.4.3
- Spring Cloud 2024.0.0
- Maven
- MySQL
- MongoDB
- Google Cloud Storage integration
- Lombok

## Project Structure

```text
Business_Service/
├── .gitmodules
├── Event_Service/
│   ├── src/
│   ├── pom.xml
│   └── mvnw
├── Media_Service/
│   ├── src/
│   ├── pom.xml
│   └── mvnw
├── User_Service/
│   ├── src/
│   ├── pom.xml
│   └── mvnw
└── README.md
```

## Prerequisites

Before running the application, ensure you have:

- Java 21 or later
- Maven or Maven Wrapper
- MySQL database
- MongoDB instance
- A running Spring Cloud Config Server at `http://localhost:8888`
- Google Cloud Storage configuration for the media service (if you intend to use cloud storage)

## Setup

1. Clone the repository and initialize submodules:

```bash
git clone <repository-url>
cd Business_Service
git submodule update --init --recursive
```

2. Configure your database and cloud settings in each service's `application.yml` or environment variables.

3. Start the necessary supporting infrastructure:
   - MySQL
   - MongoDB
   - Spring Cloud Config Server
   - Optional: Google Cloud Storage access for the media service

## Running the Services

Each service can be started independently from its folder:

```bash
cd User_Service
./mvnw spring-boot:run
```

```bash
cd Event_Service
./mvnw spring-boot:run
```

```bash
cd Media_Service
./mvnw spring-boot:run
```

On Windows, use:

```powershell
cd User_Service
mvnw.cmd spring-boot:run
```

You can also build the services with:

```bash
./mvnw clean package
```

## Service Responsibilities

### User Service
Handles user-related business logic and persistence. This service is built around Spring Data JPA and connects to MySQL.

### Event Service
Manages event content, including blog entries, destinations, and reviews. This service uses MongoDB for flexible document storage.

### Media Service
Processes uploaded media and stores metadata for media assets. It also integrates with Google Cloud Storage for file handling.

## Notes

- Each service has its own `pom.xml` and is independent.
- The services are currently configured to use a config server rather than embedding all configuration locally.
- This repository is structured as a microservice backend and is intended to be used with supporting infrastructure services such as discovery and config servers.

## Next Steps

For a production-ready setup, consider adding:

- API Gateway
- Service discovery dashboard
- Centralized logging and tracing
- Docker and Kubernetes deployment files
- CI/CD pipeline configuration
- Security and authentication layers
