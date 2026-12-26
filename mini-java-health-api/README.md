# Mini Java Health API

A tiny, dependency-free REST-style HTTP API using Java's built-in HTTP server. No Spring Boot, Maven, database, or external dependencies are required.

## Run locally

Requires JDK 17 or newer. From this directory:

```bash
javac --add-modules jdk.httpserver HealthApi.java
java --add-modules jdk.httpserver HealthApi
```

The server listens on `http://127.0.0.1:8080`. Optionally pass a different port as the first argument. Press Ctrl+C to stop the server.

## Endpoints

| Method | Path | Response |
|---|---|---|
| GET | `/health` | `{"status":"UP"}` |
| GET | `/hello` | `{"message":"Hello, world!"}` |

```bash
curl -i http://127.0.0.1:8080/health
curl -i http://127.0.0.1:8080/hello
```

Unknown paths return HTTP 404; unsupported methods return HTTP 405. This is a local learning demo, not a production service.
