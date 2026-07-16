Generate the complete Spring Boot 3 Products CRUD API application from scratch. Create every file listed below, exactly as specified. Do not skip any file. After writing all files, run `mvn compile` to verify there are no compilation errors and report the result.

---

## Files to generate

### 1. pom.xml

A Maven POM for a Spring Boot 3.3.x project with:
- `groupId`: `com.example`
- `artifactId`: `products-api`
- `version`: `0.0.1-SNAPSHOT`
- Java 21 (`maven.compiler.source` and `target`)
- Spring Boot parent `3.3.x` (use the latest 3.3 patch release)
- Dependencies:
  - `spring-boot-starter-web`
  - `spring-boot-starter-data-jpa`
  - `spring-boot-starter-validation`
  - `postgresql` (runtime scope)
  - `flyway-core`
  - `flyway-database-postgresql`
  - `org.projectlombok:lombok` (annotationProcessorPaths in maven-compiler-plugin)
  - `org.mapstruct:mapstruct:1.5.5.Final`
  - `org.mapstruct:mapstruct-processor:1.5.5.Final` (annotationProcessorPaths)
  - `org.springdoc:springdoc-openapi-starter-webmvc-ui:2.6.0`
  - `spring-boot-starter-test` (test scope)
  - `org.testcontainers:testcontainers-bom:1.20.1` (BOM, import scope)
  - `org.testcontainers:junit-jupiter` (test scope)
  - `org.testcontainers:postgresql` (test scope)
- Plugins:
  - `spring-boot-maven-plugin` (exclude lombok)
  - `jacoco-maven-plugin:0.8.12` — prepare-agent on initialize, report on test phase, check goal (minimum 0.80 line coverage) on verify phase

### 2. src/main/java/com/example/products/ProductsApplication.java

```java
@SpringBootApplication
public class ProductsApplication {
    public static void main(String[] args) {
        SpringApplication.run(ProductsApplication.class, args);
    }
}
```

### 3. src/main/java/com/example/products/entity/Product.java

JPA entity with:
- `@Entity`, `@Table(name = "products")`
- Lombok: `@Getter`, `@Setter`, `@NoArgsConstructor`, `@AllArgsConstructor`, `@Builder`
- Fields: `id` (Long, @Id @GeneratedValue IDENTITY), `name` (String, not null), `description` (String, columnDefinition TEXT), `price` (BigDecimal, precision 10 scale 2, not null), `category` (String, not null), `stockQuantity` (int, not null, default 0), `createdAt` (OffsetDateTime), `updatedAt` (OffsetDateTime)
- `@PrePersist` sets `createdAt = updatedAt = OffsetDateTime.now()`
- `@PreUpdate` sets `updatedAt = OffsetDateTime.now()`

### 4. src/main/java/com/example/products/repository/ProductRepository.java

```java
@Repository
public interface ProductRepository extends JpaRepository<Product, Long> {
    Page<Product> findByCategory(String category, Pageable pageable);
    Page<Product> findByNameContainingIgnoreCase(String name, Pageable pageable);
}
```

### 5. src/main/java/com/example/products/dto/ProductRequest.java

Record (or class with Lombok) with:
- `@NotBlank String name`
- `String description` (optional)
- `@NotNull @DecimalMin("0.00") BigDecimal price`
- `@NotBlank String category`
- `@Min(0) int stockQuantity`

### 6. src/main/java/com/example/products/dto/ProductResponse.java

Record (or class with Lombok) with all Product fields mapped (id, name, description, price, category, stockQuantity, createdAt, updatedAt).

### 7. src/main/java/com/example/products/mapper/ProductMapper.java

MapStruct mapper interface:
```java
@Mapper(componentModel = "spring")
public interface ProductMapper {
    ProductResponse toResponse(Product product);
    Product toEntity(ProductRequest request);
    void updateEntity(ProductRequest request, @MappingTarget Product product);
}
```

### 8. src/main/java/com/example/products/service/ProductService.java

`@Service` class with `@Transactional` on write methods. Constructor-injected `ProductRepository` and `ProductMapper`. Methods:
- `Page<ProductResponse> findAll(Pageable pageable)`
- `ProductResponse findById(Long id)` — throws `ProductNotFoundException` if not found
- `ProductResponse create(ProductRequest request)` — maps to entity, saves, returns response
- `ProductResponse update(Long id, ProductRequest request)` — loads entity (or throws), applies update, saves, returns response
- `void delete(Long id)` — verifies product exists (or throws), then deletes

### 9. src/main/java/com/example/products/controller/ProductController.java

`@RestController @RequestMapping("/api/v1/products")` with constructor-injected `ProductService`. Methods:
- `GET /` → `ResponseEntity<Page<ProductResponse>>` with `@PageableDefault(size = 20)`
- `GET /{id}` → `ResponseEntity<ProductResponse>`
- `POST /` → `ResponseEntity<ProductResponse>` with `@Valid @RequestBody`, returns `201 Created` with `Location` header
- `PUT /{id}` → `ResponseEntity<ProductResponse>` with `@Valid @RequestBody`
- `DELETE /{id}` → `ResponseEntity<Void>` returns `204 No Content`

Add `@Operation`, `@ApiResponse` Springdoc annotations to each method.

### 10. src/main/java/com/example/products/exception/ProductNotFoundException.java

```java
public class ProductNotFoundException extends RuntimeException {
    public ProductNotFoundException(Long id) {
        super("Product not found with id: " + id);
    }
}
```

### 11. src/main/java/com/example/products/exception/GlobalExceptionHandler.java

`@RestControllerAdvice` using Spring's `ProblemDetail` (RFC 7807, available in Spring 6+):
- Handle `ProductNotFoundException` → 404 ProblemDetail
- Handle `MethodArgumentNotValidException` → 400 ProblemDetail with field error details
- Handle generic `Exception` → 500 ProblemDetail (log the full stack trace, return generic message to client)

### 12. src/main/java/com/example/products/config/OpenApiConfig.java

```java
@Configuration
public class OpenApiConfig {
    @Bean
    public OpenAPI productsCrudOpenAPI() {
        return new OpenAPI()
            .info(new Info()
                .title("Products CRUD API")
                .description("E-commerce product catalogue management API")
                .version("v1.0.0"));
    }
}
```

### 13. src/main/resources/application.yml

```yaml
spring:
  application:
    name: products-api
  datasource:
    url: jdbc:postgresql://localhost:5432/products_db
    username: products_user
    password: products_pass
    driver-class-name: org.postgresql.Driver
  jpa:
    hibernate:
      ddl-auto: validate
    show-sql: false
    properties:
      hibernate:
        format_sql: true
        dialect: org.hibernate.dialect.PostgreSQLDialect
  flyway:
    enabled: true
    locations: classpath:db/migration
    baseline-on-migrate: true

server:
  port: 8080
  error:
    include-message: never
    include-stacktrace: never

springdoc:
  api-docs:
    path: /api-docs
  swagger-ui:
    path: /swagger-ui.html
    try-it-out-enabled: true

logging:
  level:
    root: INFO
    com.example.products: DEBUG
```

### 14. src/main/resources/db/migration/V1__create_products_table.sql

```sql
CREATE TABLE products (
    id              BIGSERIAL PRIMARY KEY,
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    price           NUMERIC(10, 2) NOT NULL CHECK (price >= 0),
    category        VARCHAR(100) NOT NULL,
    stock_quantity  INT NOT NULL DEFAULT 0 CHECK (stock_quantity >= 0),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_products_category ON products(category);
CREATE INDEX idx_products_name ON products(name);
```

### 15. src/test/java/com/example/products/unit/ProductServiceTest.java

JUnit 5 unit tests using `@ExtendWith(MockitoExtension.class)`:
- `findById_existingId_returnsProductResponse`
- `findById_nonExistentId_throwsProductNotFoundException`
- `create_validRequest_savesAndReturnsResponse`
- `update_existingId_updatesAndReturnsResponse`
- `update_nonExistentId_throwsProductNotFoundException`
- `delete_existingId_callsRepositoryDelete`
- `delete_nonExistentId_throwsProductNotFoundException`

### 16. src/test/java/com/example/products/integration/ProductControllerIT.java

Integration tests using `@Testcontainers` + `@SpringBootTest(webEnvironment = RANDOM_PORT)`:
- `@Container static PostgreSQLContainer<?> postgres` — PostgreSQL 16
- `@DynamicPropertySource` to inject the container's JDBC URL
- `@Autowired TestRestTemplate restTemplate`
- Tests:
  - `createProduct_validRequest_returns201WithLocationHeader`
  - `getProduct_existingId_returns200WithProduct`
  - `getProduct_nonExistentId_returns404`
  - `listProducts_emptyDatabase_returnsEmptyPage`
  - `updateProduct_validRequest_returns200WithUpdatedProduct`
  - `deleteProduct_existingId_returns204`
  - `createProduct_invalidPrice_returns400WithValidationErrors`

### 17. docker-compose.yml

```yaml
version: '3.9'
services:
  postgres:
    image: postgres:16-alpine
    container_name: products-postgres
    environment:
      POSTGRES_DB: products_db
      POSTGRES_USER: products_user
      POSTGRES_PASSWORD: products_pass
    ports:
      - "5432:5432"
    volumes:
      - products-pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U products_user -d products_db"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  products-pgdata:
```

### 18. .gitignore

Standard Java/Maven/IntelliJ .gitignore covering: `target/`, `.idea/`, `*.iml`, `*.class`, `.DS_Store`, `*.log`, `application-local.yml`.

---

## After writing all files

1. Run `mvn compile 2>&1` and report the result.
2. If compilation succeeds, print the full generated file tree using `find src -type f | sort`.
3. Tell the user: "Scaffold complete. Run `/build` to run the full build, or `/run` to start the app."
