# E-BookStore

A Spring Boot e-book store application with JWT authentication, book upload, cart, wishlist, reviews, checkout, and a static frontend served by the backend.

## Tech Stack

- Java 21
- Spring Boot 3.2.5
- Spring Web, Spring Security, Spring Data JPA
- JWT with `jjwt`
- H2 for local development
- Static HTML/CSS/JavaScript frontend

## Run Locally

```bash
./mvnw spring-boot:run
```

Open `http://localhost:8080`.

The local profile uses an in-memory H2 database and seeds sample books by default.
The seeded catalog uses free classic PDF links from Planet eBook and placeholder cover images from `picsum.photos`. Before deploying publicly, ensure you only include titles that are public domain or licensed for your target country.

## Test

```bash
./mvnw test
```

## Build

```bash
./mvnw clean package
```

The runnable jar is created in `target/`.

## Important Environment Variables

- `ADMIN_EMAIL`: email that receives `ROLE_ADMIN` on registration
- `JWT_SECRET`: Base64-encoded JWT signing secret
- `JWT_EXPIRATION_MS`: token lifetime in milliseconds
- `CORS_ALLOWED_ORIGINS`: comma-separated frontend origins
- `DB_URL`, `DB_DRIVER`, `DB_USERNAME`, `DB_PASSWORD`: database connection settings
- `JPA_DDL_AUTO`: Hibernate schema strategy
- `APP_UPLOAD_ROOT_DIR`: local upload folder. **Warning**: This uses the local filesystem and is not suitable for most production cloud environments (like Render, Heroku) which have ephemeral filesystems. For production, you should use an external object storage service like AWS S3.
- `APP_SEED_ENABLED`: (true/false) seed sample books in local/dev environments

Spring Boot will automatically map environment variables like `APP_SEED_ENABLED` to the `app.seed.enabled` property.

## Production Profile

Use the production profile when deploying:

```bash
SPRING_PROFILES_ACTIVE=prod java -jar target/ebookstore-0.0.1-SNAPSHOT.jar
```

For production, provide a real database, a strong `JWT_SECRET`, and explicit `CORS_ALLOWED_ORIGINS`.
# E-BookStore
