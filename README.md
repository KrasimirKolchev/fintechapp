FintechApp – Spring Boot Microservices

A portfolio project demonstrating a distributed fintech application built using Java, Spring Boot and a microservices architecture.

Architecture

The project consists of independently maintained services and shared infrastructure.

Repositories
Component	        Description
api-common	        Shared Java library
api-gateway	        API Gateway
discovery-service	Service discovery
rates-service	    Exchange rates
trading-service	    Trading operations
user-service	    User management
wallet-service	    Wallet management

Each component is maintained in its own GitHub repository and integrated into this project using Git submodules.

Technology Stack
Java and Spring Boot
Maven
Spring Cloud
Docker and Docker Compose
MySQL
Keycloak
Kafka
Feign
Observability with Prometheus, Grafana, Loki and Tempo

Repository Structure
fintechapp/
├── api-common/
├── api-gateway/
├── discovery-service/
├── rates-service/
├── trading-service/
├── user-service/
├── wallet-service/
├── observability/
├── realms/
├── docker-compose.yml
└── docker-compose-local.yml

Getting Started

Clone the complete project:

git clone --recurse-submodules https://github.com/KrasimirKolchev/fintechapp.git
cd fintechapp


Configure local environment variables as required by the Docker Compose configuration.

Start the application:

docker compose up -d

For the local development configuration:

docker compose -f docker-compose-local.yml up -d

Check running containers:

docker compose ps

Microservice Independence

Each service has its own:

Git history and GitHub repository.
Maven configuration.
Unit and integration tests.
CI/CD workflows.
Versioning and release lifecycle.

The parent repository tracks specific service commits through Git submodules.

Observability

Shared monitoring and observability configuration is maintained in the observability/ directory.

License

This project is intended as a software engineering portfolio demonstration.