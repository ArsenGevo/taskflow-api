# Docker Development Environment

## 1. Overview

The project provides a Docker Compose environment for local development.

The environment consists of:

- A Java 21 container running the Spring Boot application.
- A PostgreSQL database container. The current configuration uses the PostgreSQL 18.6 image.
- A shared Docker network used for communication between the services.
- Local bind mounts for the project source code, Maven cache, and PostgreSQL data.

The Docker configuration is intended for local development and is not a production deployment configuration.

## 2. Architecture

```text
Host
│
├── localhost:8080
│       │
│       ▼
│   taskflow-java
│   Spring Boot / Java 21
│       │
│       │ jdbc:postgresql://taskflow-db:5432/...
│       ▼
│   taskflow-db
│   PostgreSQL
│
└── localhost:5432
        Direct database access
```

Both services run in the default Docker Compose network. The application connects to PostgreSQL using the Compose service name `taskflow-db`.

## 3. Prerequisites

The following tools are required:

- Docker Engine or Docker Desktop.
- Docker Compose v2.
- Git.

Java and Maven do not need to be installed on the host.

## 4. Environment Configuration

Create the local environment file from the provided example:

```bash
cd docker
cp .env.example .env
```

The `.env` file is excluded from Git and must not be committed.

The following variables are available:

| Variable | Description | Example |
|---|---|---|
| `COMPOSE_PROJECT_NAME` | Docker Compose project name | `taskflow` |
| `HOST_UID` | Host user ID used by the Java container | `1000` |
| `HOST_GID` | Host group ID used by the Java container | `1000` |
| `DB_NAME` | PostgreSQL database name | `taskflow` |
| `DB_USER` | PostgreSQL user | `taskflow` |
| `DB_PASS` | PostgreSQL password | `secret` |

On Linux, the current UID and GID can be obtained with:

```bash
id -u
id -g
```

## 5. Starting the Environment

Run the following command from the `docker` directory:

```bash
docker compose up --build
```

After startup:

- The API is available at `http://localhost:8080`.
- PostgreSQL is available at `localhost:5432`.

To start the services in the background:

```bash
docker compose up --build -d
```

## 6. Services

### taskflow-java

The `taskflow-java` service:

- Uses the `eclipse-temurin:21-jdk` base image.
- Runs as the non-root `app` user.
- Mounts the project root into `/app`.
- Stores downloaded Maven dependencies in a local cache.
- Starts the application with `./mvnw spring-boot:run`.
- Exposes port `8080`.

### taskflow-db

The `taskflow-db` service:

- Currently uses the `postgres:18.6` image.
- Receives database credentials from the `.env` file.
- Stores database files under `docker/data/postgres-db`.
- Exposes port `5432`.

## 7. Volumes and Local Data

The environment uses the following bind mounts:

| Host path | Container path | Purpose |
|---|---|---|
| Project root | `/app` | Application source code |
| `docker/data/maven-cache` | `/home/app/.m2` | Maven dependency cache |
| `docker/data/postgres-db` | `/var/lib/postgresql` | PostgreSQL data |

Stopping or recreating containers does not automatically delete these directories.

The contents of `docker/data` must not be committed to Git.

## 8. Application Configuration

Inside Docker, the application receives the following database settings:

```text
DB_HOST=taskflow-db
DB_NAME=<value from .env>
DB_USER=<value from .env>
DB_PASS=<value from .env>
```

The JDBC URL is assembled by Spring Boot from the environment variables defined in `application.properties`.

## 9. Common Commands

Start and build the environment:

```bash
docker compose up --build
```

Start in the background:

```bash
docker compose up -d
```

View running services:

```bash
docker compose ps
```

Follow all logs:

```bash
docker compose logs -f
```

Follow application logs:

```bash
docker compose logs -f taskflow-java
```

Follow database logs:

```bash
docker compose logs -f taskflow-db
```

Restart the application:

```bash
docker compose restart taskflow-java
```

Run tests inside the Java container:

```bash
docker compose exec taskflow-java ./mvnw test
```

## 10. Stopping and Rebuilding

Stop the environment:

```bash
docker compose down
```

Rebuild the Java image after changing its Dockerfile:

```bash
docker compose up --build
```

Recreate the services:

```bash
docker compose up --build --force-recreate
```

The `docker compose down` command does not remove the local PostgreSQL data directory.

## 11. Troubleshooting

### Database connection errors during startup

Check that the database container is running:

```bash
docker compose ps
docker compose logs taskflow-db
```

Then restart the application service:

```bash
docker compose restart taskflow-java
```

### Port is already in use

Check whether ports `8080` or `5432` are already occupied by another local process or container.

### Permission errors in mounted directories

Verify that `HOST_UID` and `HOST_GID` in `docker/.env` match the current host user.

### Resetting local database data

Database files are stored in `docker/data/postgres-db`.

Removing this data permanently deletes the local development database. Stop the environment before performing a database reset.

## 12. Current Limitations

The current configuration is designed for local development.

It:

- Runs the application through the Maven Spring Boot plugin.
- Mounts the source repository into the container.
- Publishes the application and database ports on the host.
- Does not produce a standalone production application image.

Production deployment requirements must be defined separately.
