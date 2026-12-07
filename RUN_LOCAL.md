# Run locally (Rafiul Islam — Bank Management System)

## Prerequisites

- JDK **21** (`java -version`)
- **Maven** or use `./mvnw` / `mvnw.cmd` in this folder
- **MySQL** running locally (default port 3306)

## 1. Set environment variables

See [`.env.example`](.env.example). On **Windows PowerShell** (current session):

```powershell
$env:DB_HOST = "localhost"
$env:DB_PORT = "3306"
$env:DB_USERNAME = "root"
$env:DB_PASSWORD = "your_mysql_password"
$env:JWT_SECRET = "your-long-secret-key-for-jwt-signing-min-32-chars"
```

Optional **Eureka** (service registry at `http://localhost:8761/eureka`) is configured in `application.properties`. Start a Eureka server on port **8761** before the banking API if you use service discovery. Add `spring-cloud-starter-netflix-eureka-client` when your Spring Cloud release matches Spring Boot 4.

## 2. Database

Optional manual step:

```sql
CREATE DATABASE IF NOT EXISTS banking_application;
```

The JDBC URL uses `createDatabaseIfNotExist=true`, so MySQL can create the database if your user has permission.

## 3. Build and test

```powershell
.\mvnw.cmd clean test
```

## 4. Start the application

```powershell
.\mvnw.cmd spring-boot:run
```

API base URL: `http://localhost:8080`

- Swagger UI: `http://localhost:8080/swagger-ui/index.html`
- Health check: `GET http://localhost:8080/api/health` (no auth required)

## 5. Typical API flow

1. `POST /api/auth/register`
2. `POST /api/auth/login` → copy `token`
3. Add header: `Authorization: Bearer <token>`
4. `POST /api/accounts/open`, then deposit / withdraw / transfer as needed

Maintained by **Rafiul Islam** — [github.com/rafiulislam89](https://github.com/rafiulislam89)