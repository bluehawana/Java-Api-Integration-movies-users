# Movie API with JWT authentication

A Spring Boot REST API for managing movies, with user sign-up and login secured by Spring Security and JWT. Data is stored in an H2 file database and the API is documented with Swagger (springdoc-openapi).

Built as a course assignment in a 2024 Java/Spring Boot course. The assignment brief is in [requirements.md](requirements.md) and [Instructions.md](Instructions.md) (Swedish), and a short write-up is in [documentation/personal_reflections.md](documentation/personal_reflections.md).

## Features

- `POST /auth/signup` and `POST /auth/login` (login returns a JWT)
- CRUD on `/api/movies` (`GET`, `GET /{id}`, `POST`, `PUT /{id}`, `DELETE /{id}`) plus `POST /api/movies/addPredefinedMovies` to seed sample data
- Passwords hashed with BCrypt; JWT filter in front of protected endpoints
- Global exception handler for bad credentials and expired or invalid tokens
- Swagger UI and H2 console (`/h2-console`)

## Tech stack

Java 21, Spring Boot 3.2 (Web, Data JPA, Security), JJWT, H2, Lombok, springdoc-openapi, Maven.

## Running it

1. Fill in the empty values in `src/main/resources/application.properties`: `spring.datasource.url`, `server.port`, `security.jwt.secret-key` and `security.jwt.expiration-time`.
2. Start the app:

   ```bash
   ./mvnw spring-boot:run
   ```

3. Example requests are in `generated-requests.http`.

## Status

Finished course assignment, not maintained. The `.gitlab-ci.yml` pipeline belongs to the course's GitLab grading setup and does not run on GitHub.
