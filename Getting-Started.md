in progress# Getting Started

A step-by-step guide to cloning, installing, and running the REST API server locally.

## Requirements

You have the following installed:

- **Java 25 (LTS)** — `java -version`
- **Maven** — `mvn -version` (or use `./mvnw` if the project includes a Maven Wrapper)
- **Git**
- **MySQL** (or PostgreSQL, depending on the project configuration) — running locally or via Docker
- An IDE of your choice (VS Code / IntelliJ IDEA) with the Java extension installed

## 1. Clone the repository

```bash
git clone https://github.com/<org>/<repo>.git
cd <repo>
```

## 2. Set up the database

Create a local database:

```sql
CREATE DATABASE <db_name>;
```

Or spin one up via Docker:

```bash
docker run --name <container_name> \
  -e MYSQL_ROOT_PASSWORD=<password> \
  -e MYSQL_DATABASE=<db_name> \
  -p 3306:3306 \
  -d mysql:latest
```

## 3. Configure the application

Copy the example settings file and fill in your own values:

```bash
cp src/main/resources/application.properties.example src/main/resources/application.properties
```

Minimum required parameters:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/<db_name>
spring.datasource.username=<user>
spring.datasource.password=<password>
spring.jpa.hibernate.ddl-auto=update
```

> Don't commit `application.properties` with real credentials — use `.gitignore` or environment variables (`${DB_PASSWORD}`) instead.

## 4. Install dependencies

```bash
mvn clean install
```

This downloads all dependencies and builds the project, including running the tests.

To skip tests during the build:

```bash
mvn clean install -DskipTests
```

## Dependencies list:

**Framework:** Spring Boot `4.1.1` (Spring Framework `7.0.9`)

### Core

| Dependency | Purpose |
|---|---|
| `spring-boot-starter-webmvc` | REST controllers, embedded Tomcat, Jackson |
| `spring-boot-starter-data-jpa` | JPA / Hibernate persistence layer |
| `spring-boot-starter-security` | Authentication & authorization |
| `spring-boot-starter-validation` | Bean validation (`jakarta.validation`) |
| `spring-boot-h2console` | Enables the H2 web console |

### Development Tools

| Dependency | Purpose |
|---|---|
| `spring-boot-devtools` | Hot reload / auto-restart during development |
| `spring-boot-docker-compose` | Auto-manages Docker Compose services on startup |

### Databases

| Dependency | Purpose |
|---|---|
| `h2` | In-memory database (dev/testing) |
| `mysql-connector-j` | MySQL JDBC driver (production) |

### Utilities

| Dependency | Purpose |
|---|---|
| `lombok` | Reduces boilerplate (getters/setters, builders, etc.) |

### Testing

| Dependency | Purpose |
|---|---|
| `spring-boot-starter-data-jpa-test` | JPA/repository test support |
| `spring-boot-starter-security-test` | Security-focused test utilities |
| `spring-boot-starter-validation-test` | Validation test support |
| `spring-boot-starter-webmvc-test` | MockMvc, WebTestClient, REST test support |

## 5. Run the server

```bash
mvn spring-boot:run
```

By default, the server starts on `http://localhost:8080`.

## 6. Verify it's working

```bash
curl http://localhost:8080/api/v1/products
```

If you get a JSON response (even an empty list `[]`) — the server is up and running.

## Common issues

| Issue | Likely cause |
|---|---|
| `Communications link failure` | Database isn't running, or the `url`/`port` in `application.properties` is wrong |
| `Access denied for user` | Incorrect `username`/`password` |
| Port 8080 already in use | Change `server.port` in `application.properties`, or stop the process using the port |
| `Unresolved compilation problem` in the IDE despite a clean Maven build | Language server index out of sync — see [[Troubleshooting](https://claude.ai/chat/30534f7c-1a81-4f38-86a2-87321605886d#)](#) |

## Useful commands

```bash
mvn test              # run tests
mvn test-compile      # check that test code compiles without running it
mvn spring-boot:run   # run the server
```