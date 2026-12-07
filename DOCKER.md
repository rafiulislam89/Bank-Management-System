# Docker — Bank Management System

Run the full stack (MySQL + Spring Boot API) with Docker Compose. Maintained by **Rafiul Islam**.

## Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (or Docker Engine + Compose v2)

## Quick start

From the project root:

```bash
docker compose up --build
```

First build can take several minutes (Maven download inside the image).

When the API is up:

| URL | Description |
| --- | --- |
| http://localhost:8080/api/health | Health check (if merged from enhancement branch) |
| http://localhost:8080/swagger-ui/index.html | Swagger UI |
| http://localhost:8080 | API base |

## Optional environment overrides

Create a `.env` file next to `docker-compose.yml` (do not commit secrets):

```env
MYSQL_ROOT_PASSWORD=your_mysql_root_password
JWT_SECRET=your-long-jwt-signing-secret-min-32-chars
APP_PORT=8080
```

Defaults are suitable for **local development only**.

## Useful commands

```bash
# Detached mode
docker compose up --build -d

# View logs
docker compose logs -f banking-api

# Stop and remove containers (keeps MySQL volume)
docker compose down

# Stop and remove containers + database volume
docker compose down -v

# Rebuild API only
docker compose build banking-api
docker compose up -d banking-api
```

## How it works

- **mysql** — MySQL 8.4 with database `banking_application` and a named volume for data.
- **banking-api** — Multi-stage image: JDK 21 builds the JAR, JRE 21 runs it.
- The API receives `DB_HOST=mysql`, `DB_PORT`, `DB_USERNAME`, `DB_PASSWORD`, and `JWT_SECRET` so no manual shell env setup is required inside the container.

## Troubleshooting

- **API exits on startup** — Wait for MySQL healthcheck; check `docker compose logs mysql`.
- **Port 8080 in use** — Set `APP_PORT=8081` in `.env` and open `http://localhost:8081`.
- **401 on protected APIs** — Register and login via `/api/auth/*`, then send `Authorization: Bearer <token>`.