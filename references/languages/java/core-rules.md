---
name: java-core-rules
description: Core Java coding rules — bans, musts, visibility, null safety, type safety, code style, error handling, concurrency, security, structure, logging.
---

# Java Core Rules

## Absolute Bans

- **No `var`** — always explicit type
- **No `@Autowired` field injection** — constructor injection with `final` fields
- **No `public` by default** — package-private unless cross-package export needed
- **No `null` returns** — use `Optional<T>`
- **No `Map<String, Object>`** at API boundaries — model as typed record/class
- **No string concat SQL** — parameterized queries only
- **No `System.out`** — SLF4J logger
- **No wildcard imports** — explicit imports only

## Must Do

- Constructor injection, `final` fields, single constructor (no `@Autowired` needed)
- Records for DTOs/value objects, classes for Spring beans/entities
- `Objects.requireNonNull()` for public API inputs
- `@Transactional` explicit on write methods
- Jakarta Bean Validation on request DTOs + `@Valid` in controller
- JUnit 5 + Testcontainers for integration tests (no H2)
- Try-with-resources for `AutoCloseable`
- `SecureRandom` for security-sensitive random

## Visibility

- Default package-private for internal service/controller/config/component
- `public` only when truly needed for cross-package export (DTO used externally, API record, public utility)
- Fields/methods private unless there's a reason to expose

## Records vs Classes

- **Records**: DTO, request/response model, config properties (`@ConfigurationProperties`), immutable value object
- **Classes**: Spring bean (`@Service`, `@Component`, `@Configuration`, `@RestController`, `@Repository`), entity (JPA proxy requires mutable class)

## Null Safety

- Return `Optional<T>` instead of `null` from public methods
- `Objects.requireNonNull(x, "x")` for public API inputs
- No `Optional.get()` directly — use `.orElseThrow()`, `.orElse()`, `.map()`
- **Optional chain > null ternary.** Not `x != null ? x.getFoo() : defaultVal`.
  Use `Optional.ofNullable(x).map(X::getFoo).orElse(defaultVal)`

## Type Safety

- No `Map<String, Object>` / `Object` / raw generic across layer boundaries. Model as typed record/class
- No `instanceof` chain — use sealed interface + pattern matching

## Code Style

- **No `var`.** Always explicit type
- `final` for local variables that aren't reassigned (unless obvious)
- No wildcard imports (`import java.util.*`)
- **Always write import statements.** When creating new files or adding code using new classes: write full import statements in import block. NEVER use fully-qualified class names inline
- No nested ternaries — extract helper or use `Optional` chain

## Error Handling

- **Runtime exception for all business errors.** Use `ApiRuntimeException` (or project equivalent)
- Checked exceptions only for mandatory I/O declarations
- No catching generic `Exception` / `Throwable` — catch specific types
- No swallowing exceptions (empty catch or log-and-continue)
- Try-with-resources for all `AutoCloseable`

## Concurrency

- `ConcurrentHashMap` instead of `Collections.synchronizedMap()`
- `AtomicInteger` / `AtomicReference` instead of `synchronized` counter
- `CompletableFuture` or `ExecutorService` instead of raw `Thread`

## Security

- Parameterized queries. No string concat in SQL
- Never log passwords, tokens, PII
- `SecureRandom` for token/key generation, not `Random`
- No `Runtime.exec()` with user input. Use `ProcessBuilder` + array args

## Structure

- Class > 200 lines → split into service/helper
- Order within class: static fields → instance fields → constructors → public methods → package-private → private → nested types
- Object with ≥3 optional params → builder pattern or static factory

## Logging

- SLF4J + `org.slf4j.Logger`, not `System.out`
- Parameterized: `log.info("User {} logged in", userId)` — no string concat
- MDC for correlation ID / request ID at every async boundary
