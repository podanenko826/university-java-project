# University Java Project

This repository contains two Spring Boot applications built as part of Exercise 16.

## Projects

### 1. First Project Java Spring (`first-project-java-spring`)

A basic Spring MVC web application that handles HTTP GET requests and serves both plain text responses and an HTML view using Thymeleaf.

#### Technologies Used

- Java 17
- Spring Boot
- Spring Web (MVC)
- Thymeleaf
- Maven

#### Use Cases

- **Root endpoint (`GET /`)**: Returns a plain text greeting message from `HelloController`.

    <img width="1286" height="1328" alt="Screenshot 2026-12-02 at 13 57 24" src="https://github.com/user-attachments/assets/37e93203-1ee9-4c4a-b5d7-5887d58bab49" />

- **Greeting view (`GET /greeting?name=Vistula`)**: Renders the `greeting.html` Thymeleaf template with a dynamic `name` parameter and a static image (`cat.png`).

    <img width="1286" height="1328" alt="Screenshot 2026-12-02 at 14 07 24" src="https://github.com/user-attachments/assets/5cb1841d-f133-4e6e-96be-2fa99481820d" />

---

### 2. First REST API Spring (`First-Rest-Api-Spring`)

A backend REST API for managing products (`Product`) with full CRUD operations, custom exception handling, interactive API documentation via Swagger UI, and persistence in an in-memory H2 database using Spring Data JPA.

#### Technologies Used

- Java 17
- Spring Boot
- Spring Web
- Spring Data JPA & Hibernate
- H2 Database (in-memory)
- Springdoc OpenAPI (Swagger UI)

- Gradle

#### Use Cases

- **Swagger UI Overview (`/swagger-ui/index.html`)**: Displays all available endpoints under `product-controller` and the request/response schemas.

    <img width="1286" height="1328" alt="Screenshot 2026-12-02 at 14 10 29" src="https://github.com/user-attachments/assets/1b56baa4-9f44-4afc-9ad2-bb2575230bce" />

- **Create a product (`POST /api/v1/products`)**: Accepts a JSON body with a product name and returns the created product with HTTP `201 Created`.

    <img width="1242" height="1284" alt="Screenshot 2026-12-02 at 14 18 08" src="https://github.com/user-attachments/assets/000db3b8-7aff-4161-985d-4de6c652cd1d" />

- **Get a product by ID (`GET /api/v1/products/{id}`)**: Returns the product matching the given ID with HTTP `200 OK`.

    <img width="1286" height="1328" alt="Screenshot 2026-12-02 at 14 19 22" src="https://github.com/user-attachments/assets/7f7e928a-0f0b-46b8-bdcd-515b8ef35eee" />

- **Error handling (`GET /api/v1/products/{id}` for a non-existent ID)**: Returns HTTP `404 Not Found` with a JSON error message (`Product with {id} not found`) handled by `ProductExceptionAdvisor`.

    <img width="1286" height="1328" alt="Screenshot 2026-12-02 at 14 20 07" src="https://github.com/user-attachments/assets/cbad4c7f-ac40-4b98-8010-5a483ff5f342" />

- **Get all products (`GET /api/v1/products`)**: Returns a JSON list of all stored products with HTTP `200 OK`.

    <img width="1286" height="1328" alt="Screenshot 2026-12-02 at 14 21 35" src="https://github.com/user-attachments/assets/2edfe188-66fb-4ed8-b616-e5366cdc5928" />

- **Update a product (`PUT /api/v1/products/{id}`)**: Updates an existing product's name and returns the updated object with HTTP `200 OK`.

    <img width="1286" height="1328" alt="Screenshot 2026-12-02 at 14 22 52" src="https://github.com/user-attachments/assets/b0717a0e-30b7-44ac-b805-726f729cae32" />

- **Delete a product (`DELETE /api/v1/products/{id}`)**: Deletes the product with the given ID and returns HTTP `204 No Content`.

    <img width="1286" height="1328" alt="Screenshot 2026-12-02 at 14 24 03" src="https://github.com/user-attachments/assets/c0162cc9-d484-4d51-a799-16e74c871df4" />

- **H2 Database Console (`/console/`)**: Connects to `jdbc:h2:mem:testdb` to inspect the `PRODUCTS` table and verify persisted records with SQL queries.

    <img width="1286" height="1328" alt="Screenshot 2026-12-02 at 14 26 54" src="https://github.com/user-attachments/assets/bdeae382-0f1e-4111-91ce-9132cc39b1fb" />

