# Backend Configuration

## Environment Variables

| Variable | Description | Example |
|---|---|---|
| `SPRING_DATASOURCE_URL` | JDBC connection string | `jdbc:postgresql://postgres:5432/getintouch_db` |
| `SPRING_DATASOURCE_USERNAME` | Database username | `getintouch_user` |
| `SPRING_DATASOURCE_PASSWORD` | Database password | `changeme` |
| `JWT_SECRET` | HMAC-SHA256 signing key (min 32 chars) | `a_very_long_random_secret_key_here` |
| `JWT_EXPIRATION` | Token lifetime in milliseconds | `3600000` (1 hour) |
| `ADMIN_SECRET` | Required to register admin accounts | `secure_admin_key` |
| `ALLOWED_ORIGINS` | CORS allowed origin | `https://getintouch.aroncalvert.dev` |
| `SPRING_PROFILES_ACTIVE` | Spring profile | `dev` or `prod` |
| `LOGGING_LEVEL_ROOT` | Root log level | `INFO` |
| `LOGGING_LEVEL_SPRING_SECURITY` | Spring Security log level | `WARN` |
| `LOGGING_LEVEL_SPRING_WEB` | Spring Web log level | `INFO` |
| `LOGGING_LEVEL_APP` | Application log level | `INFO` |

---

## Running the Backend Locally

The backend is intended to be run via Docker Compose from the `infra/` directory. See the [Infrastructure Documentation](Infrastructure-Documentation) for full setup steps.

To run the Spring Boot app alone (requires a running PostgreSQL instance):

```bash
cd backend
./mvnw spring-boot:run
```

The API will be available at `http://localhost:8080/api`.
