# TaskFlow API

## Project Overview

TaskFlow API is a Spring Boot backend application that provides RESTful services for task management.

The project uses PostgreSQL for persistent storage and provides a Docker Compose environment for local development.

## Technology Stack

- Java 21
- Spring Boot
- Spring Data JPA
- Spring Boot Actuator
- Maven
- PostgreSQL
- Docker
- Docker Compose

## Prerequisites

The following tools are required:

- Docker Engine or Docker Desktop.
- Docker Compose v2.
- Git.

Java and Maven do not need to be installed on the host. The application and all Maven commands run inside the Java container.

## Quick Start

Create the local environment file:

```bash
cd docker
cp .env.example .env
```

Review the database credentials and host UID/GID in `.env`, then start the environment:

```bash
docker compose up --build
```

The application will be available at:

```text
http://localhost:8080
```

PostgreSQL will be available at:

```text
localhost:5432
```

For detailed configuration and Docker commands, see [Docker Development Environment](docs/docker.md).

## Running Tests

When the Docker environment is running, execute the complete test suite inside the Java container:

```bash
cd docker
docker compose exec taskflow-java ./mvnw test
```

## Building the Application

Compile the project, run tests, and create the executable JAR inside the Java container:

```bash
cd docker
docker compose exec taskflow-java ./mvnw clean package
```

The resulting artifact is created in the `target` directory.

## Repository Structure

```text
taskflow-api/
├── docker/
│   ├── data/
│   ├── sources/
│   │   └── java/
│   │       └── Dockerfile
│   ├── .env.example
│   └── docker-compose.yml
├── docs/
│   ├── docker.md
│   └── gitflow.md
├── src/
│   ├── main/
│   │   ├── java/
│   │   └── resources/
│   └── test/
│       └── java/
├── pom.xml
├── mvnw
└── README.md
```

## Development Workflow

Development follows a branch-based Git workflow:

- The `main` branch is the integration branch.
- Each Jira task is implemented in a separate branch created from `main`.
- Branch names include the corresponding Jira issue key.
- Changes are submitted through Pull Requests.
- Code Review approval is required before merging into `main`.

For detailed rules, see [Git Flow](docs/gitflow.md).

## Documentation

- [Docker Development Environment](docs/docker.md) — Local environment configuration, services, volumes, commands, and troubleshooting.
- [Git Flow](docs/gitflow.md) — Branching strategy, commit conventions, Pull Requests, and Code Review rules.

## Project Status

The project is under active development.
