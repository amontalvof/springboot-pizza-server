# 🍕 Pizza Store — Server

REST API for a full-stack pizza ordering app. It manages the product catalog, extra toppings/options and customer orders.

**Live demo:** [spring-pizza-store.netlify.app](https://spring-pizza-store.netlify.app/)  
**Frontend repo:** [springboot-pizza-client](https://github.com/amontalvof/springboot-pizza-client)

## Tech stack

- Java 17
- Spring Boot 2.7 (Web, Data JPA, Validation, Security)
- MySQL
- Springdoc OpenAPI (Swagger UI)
- Lombok
- JUnit + H2 for tests

## Features

- CRUD endpoints for **products**, **extra options** and **orders**
- Layered architecture: controllers → services → repositories (Spring Data JPA)
- Request validation and centralized error handling (`@ControllerAdvice`)
- Interactive API docs with Swagger UI

## Project structure

```
src/main/java/com/server
├── config         # OpenAPI configuration
├── controllers    # REST controllers
├── errors         # Exception handling
├── models         # JPA entities
├── repositories   # Spring Data repositories
├── security       # Spring Security configuration
├── services       # Business logic
└── utils
```

## Getting started

### Prerequisites

- Java 17
- Maven
- A MySQL database

### Environment variables

Create a `.env.properties` file in the project root:

```properties
PORT=8080
DB_HOSTNAME=localhost
DB_PORT=3306
DB_NAME=pizza_store
DB_USER=root
DB_PASS=your_password
```

### Run

```bash
./mvnw spring-boot:run
```

API docs: `http://localhost:8080/swagger-ui/index.html`

## Author

**Andy Montalvo** — [Portfolio](https://andymontalvowd-portfolio.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/andy-montalvo-6a9a37148) · [GitHub](https://github.com/amontalvof)
