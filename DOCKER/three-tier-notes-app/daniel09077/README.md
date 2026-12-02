# Three-Tier Notes Application

## Project Overview

A containerized three-tier Notes application built with Python and FastAPI. The application allows users to create, retrieve, update and delete notes (CRUD operations), with PostgreSQL providing persistent data storage.

The application uses Nginx as a reverse proxy to route incoming client requests to the FastAPI backend.

## Architecture

The application consists of three tiers:

| Tier | Technology | Responsibility |
|---|---|---|
| Presentation | Nginx | Receives incoming requests and forwards them to FastAPI. |
| Application | Python, FastAPI | Handles application logic and API requests. |
| Data | PostgreSQL | Stores notes and provides persistent data storage. |

**SQLAlchemy** is used as the ORM and database toolkit to manage database connections and interactions between the FastAPI application and PostgreSQL.

### Application Architecture Diagram

The diagram below illustrates the application's three-tier architecture and how requests flow between the different services.
![Application Architecture](evidence/architecture.drawio.png)
Client requests are received by Nginx, which acts as a reverse proxy and forwards them to the FastAPI application. FastAPI handles the application logic and communicates with PostgreSQL through SQLAlchemy to perform database operations.

The services run in separate Docker containers and communicate over Docker networks. PostgreSQL stores application data persistently, while Nginx provides the entry point for incoming client traffic.

The architecture separates presentation, application logic and data storage into independent services, making the application easier to manage, maintain and scale.

## Technologies Used

- Python
- FastAPI
- SQLAlchemy
- PostgreSQL
- Nginx
- Docker
- Docker Compose

## Project Structure

The project is organized into the following directories:

- `app/` – Contains the application source code.
- `infra/` – Contains infrastructure and deployment configuration files, including Docker Compose and Nginx configuration.

Additional configuration files:

- `.env.example` – Template containing the required environment variables.
- `.env` – Holds environment-specific configuration and sensitive credentials. This file should not be committed to version control.
- `.gitignore` – Specifies files and directories Git should ignore.

## Prerequisites

- Git
- Docker Engine
- Docker Compose plugin

PostgreSQL and Nginx do not need to be installed locally because they run as Docker containers.

## Environment Configuration

Clone the repository:

```bash
git clone <repository-url>
cd <project-directory>
```

Create your environment file from the provided template:

```bash
cp .env.example .env
```

Update the `.env` file with the appropriate configuration values.

## Deployment

Build the required images and start the application:

```bash
docker compose up -d --build
```

To verify the running services:

```bash
docker compose ps
```

## Container Lifecycle Management

Start the application:

```bash
docker compose up -d
```

Stop and remove the containers and project networks:

```bash
docker compose down
```

Named volumes are preserved by default when using `docker compose down`.

To rebuild images and restart the application:

```bash
docker compose up -d --build
```

## Health Checks and Service Dependencies

Docker Compose manages service startup dependencies using `depends_on` and health-check conditions.

- FastAPI waits for PostgreSQL to become healthy.
- Nginx waits for FastAPI to become healthy.
- Docker periodically executes configured health checks to monitor container health.

Health checks report container health but do not automatically repair application or database failures.

## API Documentation

FastAPI provides interactive API documentation through Swagger UI.

Once the application is running, access:

- **Swagger UI:** `http://localhost:8080/docs`
- **Health Check:** `http://localhost:8080/health`

The `/notes` endpoint provides the application's note-management operations.

