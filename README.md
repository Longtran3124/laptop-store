# Laptop Store Backend

Backend API for a laptop store application built with Spring Boot.

## Tech Stack

- Java 17
- Spring Boot 3.4.5
- Spring Security
- Spring Data JPA
- MySQL
- Redis
- WebSocket
- Maven
- Cloudinary
- VNPAY sandbox

## Requirements

- JDK 17
- MySQL
- Redis

## Configuration

The real config file is ignored by Git because it contains secrets:

```text
src/main/resources/application.properties
```

Create it from the example file:

```bash
copy src\main\resources\application.example.properties src\main\resources\application.properties
```

Then update the database, mail, JWT, Cloudinary, and VNPAY values.

Do not commit `application.properties`.

## Run

```bash
.\mvnw spring-boot:run
```

The server runs on:

```text
http://localhost:8081
```

## Build

```bash
.\mvnw clean compile
```

## Notes

- MySQL database name in the example config is `laptop_store`.
- Redis is expected at `localhost:6379`.
- `application.example.properties` is safe to commit. `application.properties` is not.
