---
name: java-spring-boot
description: Spring Boot patterns — controllers, services, repositories, entities, configuration, exception handling.
---

# Spring Boot Patterns

## Configuration

- `@ConfigurationProperties` record + `@ConfigurationPropertiesScan`. No `@Value` unless single value needed
- Profile-specific config in `application-{profile}.yml`
- Secrets via env vars, never hardcoded in yml

## Controllers

- Method returns `BaseResponse<T>` (or equivalent envelope) when using all-HTTP-200 convention
- Validate request DTO with Jakarta Bean Validation + `@Valid` on controller param
- No business logic in controller — delegate to service
- `@RestController` + `@RequestMapping("/base")` at class level

## Services

- `@Service` on class, package-private by default
- Read methods: `@Transactional(readOnly = true)`
- Write methods: `@Transactional` explicit
- Business exceptions thrown from service, not from repository

## Repositories

- Spring Data JPA: extend `JpaRepository<Entity, UUID>`
- Query method naming: `findByEmail`, `existsByLicenseKey` — follow Spring Data DSL
- Complex queries → `@Query` JPQL / native SQL

## Entities

- Class (not record) — JPA proxy needs mutable
- `@Entity @Table(name = "snake_case_table")`
- UUID PK. Equals/hashCode based on `id` only
- No Lombok `@Data` on entities
- Protected no-arg constructor for JPA. Real constructor package-private taking required fields
- Expose getters, not setters. Mutation through named methods (`account.rename(...)`)

## Exception Handling

### ApiException Convention

Use `ApiStatus` (enum) + `ApiRuntimeException`. All endpoints return HTTP 200 with status in body.

```java
// Static factory (preferred)
throw ApiRuntimeException.notFound("User not found: " + email);
throw ApiRuntimeException.badRequest("Invalid email format");
throw ApiRuntimeException.unauthorized("Token expired");
throw ApiRuntimeException.conflict("Email already registered");

// Constructor with enum
throw new ApiRuntimeException(ApiStatus.SERVER_ERROR);
throw new ApiRuntimeException(ApiStatus.NOT_FOUND, "Custom message");

// Wrap other exception
try {
    externalCall();
} catch (IOException e) {
    throw new ApiRuntimeException(ApiStatus.SERVER_ERROR, "External service failed", e);
}
```

### Global Exception Handler

```java
@RestControllerAdvice
class GlobalExceptionHandler {

    private static final Logger log = LoggerFactory.getLogger(GlobalExceptionHandler.class);

    @ExceptionHandler(ApiRuntimeException.class)
    ResponseEntity<BaseResponse<Object>> handleApiRuntime(ApiRuntimeException ex) {
        return ok(new BaseResponse<>(ex.getCode(), ex.getMessage(), ex.getData()));
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    ResponseEntity<BaseResponse<Object>> handleBodyValidation(MethodArgumentNotValidException ex) {
        String message = ex.getBindingResult().getFieldErrors().stream()
            .findFirst()
            .map(err -> err.getField() + ": " + err.getDefaultMessage())
            .orElse("Validation failed");
        return ok(new BaseResponse<>(ApiStatus.INVALID_REQUEST, message));
    }

    @ExceptionHandler(Exception.class)
    ResponseEntity<BaseResponse<Object>> handleUnexpected(Exception ex) {
        log.error("Unhandled exception", ex);
        return ok(new BaseResponse<>(ApiStatus.SERVER_ERROR));
    }

    private static <T> ResponseEntity<BaseResponse<T>> ok(BaseResponse<T> body) {
        return ResponseEntity.status(HttpStatus.OK).body(body);
    }
}
```

## Scaffolding

### pom.xml Essentials

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>4.0.5</version>
</parent>

<properties>
    <java.version>25</java.version>
</properties>

<dependencies>
    spring-boot-starter-web
    spring-boot-starter-validation
    spring-boot-starter-actuator
    spring-boot-starter-data-jpa
    postgresql (runtime)
    flyway-core + flyway-database-postgresql (runtime)
    spring-boot-starter-security
    spring-boot-starter-test (test)
    spring-boot-testcontainers (test)
    testcontainers-junit-jupiter (test)
    testcontainers-postgresql (test)
</dependencies>
```

### application.yml Critical Settings

```yaml
spring:
  jpa:
    open-in-view: false
    hibernate:
      ddl-auto: validate
  flyway:
    enabled: true
    baseline-on-migrate: true
server:
  shutdown: graceful
```

### Package Structure

```
dev.company.project/
├── ProjectApplication.java
├── config/
│   ├── SecurityConfig.java
│   └── GlobalExceptionHandler.java
└── {feature}/
    ├── {Feature}Controller.java
    ├── {Feature}Service.java
    ├── {Feature}Repository.java
    ├── {Feature}.java (entity)
    ├── {Feature}Request.java (record)
    └── {Feature}Response.java (record)
```
