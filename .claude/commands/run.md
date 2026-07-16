Start the Products CRUD API locally. This command starts the PostgreSQL container and then launches the Spring Boot application.

## Steps

### 1. Check Docker is running

```bash
docker info 2>&1 | head -5
```

If Docker is not running, stop and tell the user: "Docker Desktop is not running. Start it and re-run `/run`."

### 2. Check if port 5432 is already in use

```bash
lsof -i :5432 2>&1 | head -5
```

If a process is already using port 5432 (and it is NOT the products-postgres container), warn the user before continuing.

### 3. Start the database container

```bash
docker-compose up -d 2>&1
```

### 4. Wait for PostgreSQL to be healthy

Poll until the container reports healthy (max 30 seconds):

```bash
for i in $(seq 1 30); do
  STATUS=$(docker inspect --format='{{.State.Health.Status}}' products-postgres 2>/dev/null)
  if [ "$STATUS" = "healthy" ]; then
    echo "PostgreSQL is ready."
    break
  fi
  echo "Waiting for PostgreSQL... ($i/30)"
  sleep 1
done
```

If still not healthy after 30 seconds, stop and tell the user to check `docker logs products-postgres`.

### 5. Start the Spring Boot application

```bash
mvn spring-boot:run 2>&1
```

### 6. Report startup

Once you see `Started ProductsApplication` in the output, report:

```
APP RUNNING
===========
Application:  http://localhost:8080
Swagger UI:   http://localhost:8080/swagger-ui.html
API docs:     http://localhost:8080/api-docs
Health check: curl http://localhost:8080/actuator/health

Press Ctrl+C to stop the application.
```

### Stopping

To stop everything cleanly:
```bash
# Stop the Spring Boot app with Ctrl+C in the terminal running it, then:
docker-compose down
```
