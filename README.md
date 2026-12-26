# FitnessTracker

A Spring Boot REST API for managing users, logging fitness activities, and storing workout recommendations backed by MySQL, with JWT-based authentication, OpenAPI/Swagger UI documentation, and container packaging via Maven Jib and Docker Compose.

> **Note:** Although the repository is named `FitnessTracker-monorepo`, it currently contains a single Spring Boot Maven backend service.

---

## Features

- **User Management & Authentication**
  - Register users with BCrypt-hashed passwords and role assignment (`USER` by default, or `ADMIN`).
  - Log in with email and password to receive a signed JWT token.
  - List registered users (`email`, `firstName`, `lastName`).
- **Activity Tracking**
  - Log workouts with activity type, duration, calories burned, start time, and flexible JSON `additionalMetrics`.
  - Retrieve all activities for a user via the `X-User-ID` request header.
- **Recommendations**
  - Save structured recommendations linked to a user and an activity (`improvements`, `suggestions`, and `safety` stored as JSON arrays).
  - Retrieve a recommendation by ID or list recommendations for a specific activity.
- **API Documentation**
  - Interactive OpenAPI 3 / Swagger UI powered by SpringDoc.
- **Container Packaging**
  - Configured with `jib-maven-plugin` to build a container image without a `Dockerfile`, alongside a `docker-compose.yaml` service definition.

---

## Tech Stack

| Category | Technology |
| --- | --- |
| Language | Java 24 |
| Framework | Spring Boot 4.0.1 (`spring-boot-starter-webmvc`) |
| Persistence | Spring Data JPA / Hibernate (`MySQLDialect`) |
| Database | MySQL (`mysql-connector-j`) |
| Security | Spring Security + BCrypt |
| JWT | JJWT 0.13.0 (`jjwt-api`, `jjwt-impl`, `jjwt-jackson`) |
| API Docs | SpringDoc OpenAPI 3.0.0 (`springdoc-openapi-starter-webmvc-ui`) |
| JSON Binding | Eclipse Yasson 3.0.4 |
| Boilerplate Reduction | Lombok |
| Build Tool | Maven (with included Maven Wrapper `mvnw` / `mvnw.cmd`) |
| Containerization | Jib Maven Plugin 3.5.1 & Docker Compose |

---

## Project Structure

```text
FitnessTracker-monorepo/
├── .env                                # Local DB environment variables (see Security Notes)
├── .gitattributes
├── .gitignore
├── docker-compose.yaml                 # Compose config for the API container (port 5000)
├── mvnw / mvnw.cmd                     # Maven Wrapper scripts
├── pom.xml                             # Maven dependencies, Java 24, and Jib config
└── src/
    ├── main/
    │   ├── java/com/example/FitnessTracker/
    │   │   ├── FitnessTrackerApplication.java
    │   │   ├── controller/
    │   │   │   ├── ActivityController.java
    │   │   │   ├── RecommendationController.java
    │   │   │   └── UseController.java
    │   │   ├── dto/
    │   │   │   ├── ActivityRequest.java
    │   │   │   ├── ActivityResponse.java
    │   │   │   ├── AuthRequest.java
    │   │   │   ├── AuthResponse.java
    │   │   │   ├── LoginRequest.java
    │   │   │   ├── LoginResponse.java
    │   │   │   └── RecommendationRequest.java
    │   │   ├── model/
    │   │   │   ├── Activity.java
    │   │   │   ├── ActivityType.java
    │   │   │   ├── Recommendation.java
    │   │   │   ├── User.java
    │   │   │   └── UserRole.java
    │   │   ├── repositary/
    │   │   │   ├── ActivityRepositary.java
    │   │   │   ├── RecommendationRepository.java
    │   │   │   └── UserRepositary.java
    │   │   ├── security/
    │   │   │   ├── CustomUserDetailsService.java
    │   │   │   ├── JwtAuthFilters.java
    │   │   │   ├── JwtUtils.java
    │   │   │   └── SecurityConfig.java
    │   │   └── service/
    │   │       ├── ActivityService.java
    │   │       ├── RecommendationService.java
    │   │       └── UserService.java
    │   └── resources/
    │       └── application.properties
    └── test/
        └── java/com/example/FitnessTracker/
            └── FitnessTrackerApplicationTests.java
```

---

## Data Models

### Entities

- **`User`** (`UUID` id, unique `email`, `password`, `firstName`, `lastName`, `role`, `createdAt`, `updatedAt`)
  - Has one-to-many relationships with `Activity` and `Recommendation`.
- **`Activity`** (`UUID` id, `user_id` FK, `type`, `additionalMetrics` JSON, `duration`, `caloriesBurned`, `startTime`, `createdAt`, `updatedAt`)
  - Has a one-to-many relationship with `Recommendation`.
- **`Recommendation`** (`UUID` id, `type`, `user_id` FK, `activity_id` FK, `recommendation` up to 2000 chars, `improvements` JSON array, `suggestions` JSON array, `safety` JSON array, `createdAt`, `updatedAt`)

### Enums

- **`UserRole`**: `USER`, `ADMIN`
- **`ActivityType`**: `RUNNING`, `WALKING`, `CYCLING`, `SWIMMING`, `WEIGHT_TRAINING`, `YOGA`, `CARDIO`, `STRETCHING`, `OTHER`

---

## Configuration

`src/main/resources/application.properties` configures the server on port **`5000`**, enables Hibernate schema auto-update (`ddl-auto=update`) with SQL logging (`show-sql=true`), and reads database credentials from environment variables:

```env
DB_URL=jdbc:mysql://localhost:3306/<database_name>
DB_USERNAME=<mysql_username>
DB_PASSWORD=<mysql_password>
```

> Make sure the target MySQL database exists before starting the application. Tables are automatically created/updated by Hibernate.

---

## Getting Started

### Prerequisites

- **Java 24**
- **MySQL** running and accessible via `DB_URL`
- **Maven** (optional — Maven Wrapper `mvnw` / `mvnw.cmd` is included)
- **Docker & Docker Compose** (optional, for running as a container)

### Run Locally

1. Clone the repository:

   ```bash
   git clone https://github.com/srisaimaddikuntla08/FitnessTracker-monorepo.git
   cd FitnessTracker-monorepo
   ```

2. Set the required environment variables (`DB_URL`, `DB_USERNAME`, `DB_PASSWORD`) in your shell or IDE run configuration.

3. Start the application with the Maven Wrapper:

   **Windows (PowerShell):**
   ```powershell
   .\mvnw.cmd spring-boot:run
   ```

   **macOS / Linux:**
   ```bash
   ./mvnw spring-boot:run
   ```

4. Access the API and documentation:
   - Base URL: `http://localhost:5000`
   - Swagger UI: `http://localhost:5000/swagger-ui.html`
   - OpenAPI JSON: `http://localhost:5000/v3/api-docs`

### Build Package

```bash
./mvnw clean package
```

### Container Build & Docker Compose

`pom.xml` configures Jib (`jib-maven-plugin` 3.5.1) with the target image `srisai1008/fitness-tracker:latest`, while `docker-compose.yaml` references `fitness-tracker:latest` on port `5000:5000` and loads variables from `.env`.

> `docker-compose.yaml` does **not** include a MySQL container. You need an external or host MySQL instance reachable from inside the container (for example, using `host.docker.internal` instead of `localhost` in `DB_URL` on Docker Desktop).

To run with Docker Compose:

```bash
# Ensure the image referenced in docker-compose.yaml exists locally (or update the image tag)
docker compose up -d
```

To build with Jib to your local Docker daemon (requires Docker):

```bash
./mvnw compile jib:dockerBuild -Dimage=fitness-tracker:latest
```

---

## API Endpoints

### Access Rules (`SecurityConfig`)

- `/api/user/**`, `/swagger-ui/**`, `/swagger-ui.html`, `/v3/api-docs/**` — **Public**
- `/api/admin/**` — Requires role `Admin` *(no controller endpoints currently implemented)*
- All other endpoints — **Authenticated** (`Authorization: Bearer <token>`)

### Users & Auth (`/api/user`)

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/api/user/create` | Create a new user account |
| `POST` | `/api/user/login` | Authenticate user and return a JWT token |
| `GET` | `/api/user/users` | Get all registered users |

**`POST /api/user/create` Request Body:**
```json
{
  "email": "user@example.com",
  "password": "your-password",
  "firstName": "Jane",
  "lastName": "Doe",
  "role": "USER"
}
```

**`POST /api/user/login` Request Body:**
```json
{
  "email": "user@example.com",
  "password": "your-password"
}
```

**`POST /api/user/login` Response Body:**
```json
{
  "token": "<jwt-token>",
  "user": {
    "email": "user@example.com",
    "lastName": "Doe",
    "firstName": "Jane"
  }
}
```

### Activities (`/api/activities`)

Requires `Authorization: Bearer <token>`.

| Method | Endpoint | Headers / Body | Description |
| --- | --- | --- | --- |
| `POST` | `/api/activities` | Body: `ActivityRequest` | Log a new activity |
| `GET` | `/api/activities` | Header: `X-User-ID: <userId>` | List all activities for a user |

**`POST /api/activities` Request Body:**
```json
{
  "userId": "<user-uuid>",
  "type": "RUNNING",
  "duration": 30,
  "caloriesBurned": 320,
  "startTime": "2026-01-15T07:30:00",
  "additionalMetrics": {
    "distanceKm": 5.0,
    "avgHeartRate": 152
  }
}
```

### Recommendations (`/api/recommendation`)

Requires `Authorization: Bearer <token>`.

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/api/recommendation/generate` | Store a recommendation for a user and activity |
| `GET` | `/api/recommendation/{id}` | Get a recommendation by its ID |
| `GET` | `/api/recommendation/activity/{id}` | Get all recommendations for an activity ID |

**`POST /api/recommendation/generate` Request Body:**
```json
{
  "userId": "<user-uuid>",
  "activityId": "<activity-uuid>",
  "improvements": ["Maintain a steadier pace during the final kilometer"],
  "suggestions": ["Add a 10-minute cooldown jog"],
  "safety": ["Stay hydrated before and after running"]
}
```

---

## Testing

```bash
./mvnw test
```

> Currently, `FitnessTrackerApplicationTests` has `@SpringBootTest` commented out and contains only an empty `contextLoads()` method.

---

## Notes & Known Limitations

- **Committed `.env` file:** `.env` is listed in `.gitignore` but is currently tracked in the repository. Consider removing it from git history (`git rm --cached .env`) and rotating database credentials.
- **JWT handling:**
  - `JwtUtils` uses a hardcoded signing secret and a 48-hour expiration (`172800000` ms). Move the secret to an environment variable before deploying.
  - `JwtUtils.validateJwtToken(...)` catches parsing exceptions and still returns `true`.
  - `JwtAuthFilters` passes the raw `jwt` string instead of the parsed `role` claim into `SimpleGrantedAuthority`.
- **Role mismatch:** `SecurityConfig` checks `hasRole("Admin")` while `UserRole` defines `ADMIN` (and no `/api/admin/**` controller exists yet).
- **Recommendation storage:** `POST /api/recommendation/generate` persists the submitted `improvements`, `suggestions`, and `safety` arrays directly; it does not call an external AI model or populate `type`, `recommendation`, `createdAt`, or `updatedAt`.
- **User creation response:** `POST /api/user/create` currently returns the `User` entity directly, which includes the BCrypt-hashed `password` field.
- **Docker image tag mismatch:** `pom.xml` configures Jib with `srisai1008/fitness-tracker:latest`, whereas `docker-compose.yaml` expects `fitness-tracker:latest`.
- **Spring Boot note:** Spring Boot `4.0.1` loads `application.properties` directly; running locally outside an IDE/plugin that reads `.env` requires exporting `DB_URL`, `DB_USERNAME`, and `DB_PASSWORD` into your environment.
