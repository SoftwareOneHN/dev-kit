---
name: java-testing
description: Java testing patterns — integration tests with Testcontainers, unit tests with Mockito, Spring Boot 4 notes, JPA testing.
---

# Java Testing

## Integration Test Skeleton (Spring Boot 4 + Testcontainers)

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@Testcontainers
@ActiveProfiles("test")
class AccountControllerTest {

    @Container
    @ServiceConnection
    static PostgreSQLContainer postgres = new PostgreSQLContainer("postgres:18-alpine");

    @LocalServerPort
    int port;

    private RestClient client() {
        return RestClient.create("http://localhost:" + port);
    }

    @Test
    void shouldCreateAccount_whenValidRequest() {
        Map<String, Object> body = client()
            .post().uri("/accounts")
            .contentType(MediaType.APPLICATION_JSON)
            .body(Map.of("email", "alice@example.com", "displayName", "Alice"))
            .retrieve().body(Map.class);

        assertThat(body).containsEntry("code", 1);
    }
}
```

## Unit Test Skeleton

```java
@ExtendWith(MockitoExtension.class)
class AccountServiceTest {

    @Mock
    AccountRepository repository;

    @InjectMocks
    AccountService service;

    @Test
    void shouldReturnAccount_whenEmailExists() {
        Account account = new Account("alice@example.com", "Alice");
        when(repository.findByEmail("alice@example.com")).thenReturn(Optional.of(account));

        Account result = service.findByEmail("alice@example.com");

        assertThat(result.getEmail()).isEqualTo("alice@example.com");
    }
}
```

## Spring Boot 4 Notes

- `TestRestTemplate` removed. Use `RestClient`
- Testcontainers 2.0: `org.testcontainers:testcontainers-junit-jupiter`, `testcontainers-postgresql`
- `@ServiceConnection` auto-wires container → datasource. No manual `@DynamicPropertySource`

## Test Conventions

- Method naming: `shouldX_whenY()`
- `@ParameterizedTest` when testing multiple input variations
- JUnit 5 + Testcontainers for integration tests — no H2/HSQLDB
- `@SpringBootTest(webEnvironment = RANDOM_PORT)` with `RestClient` via `@LocalServerPort`

## JPA Entity Skeleton

```java
@Entity
@Table(name = "accounts")
class Account {

    @Id
    private UUID id;

    @Column(nullable = false, unique = true)
    private String email;

    @Column(name = "display_name")
    private String displayName;

    @Column(name = "created_at", nullable = false, updatable = false)
    private OffsetDateTime createdAt;

    protected Account() {}

    Account(String email, String displayName) {
        this.email = Objects.requireNonNull(email, "email");
        this.displayName = displayName;
    }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Account other)) return false;
        return id != null && id.equals(other.id);
    }

    @Override
    public int hashCode() {
        return getClass().hashCode();
    }
}
```

## Repository Skeleton

```java
interface AccountRepository extends JpaRepository<Account, UUID> {
    Optional<Account> findByEmail(String email);
    boolean existsByEmail(String email);
}
```

## Service Skeleton

```java
@Service
class AccountService {

    private final AccountRepository repository;

    AccountService(AccountRepository repository) {
        this.repository = repository;
    }

    @Transactional(readOnly = true)
    Account findByEmail(String email) {
        return repository.findByEmail(email)
            .orElseThrow(() -> new ApiRuntimeException(ApiStatus.NOT_FOUND,
                "Account not found: " + email));
    }

    @Transactional
    Account create(String email, String displayName) {
        if (repository.existsByEmail(email)) {
            throw new ApiRuntimeException(ApiStatus.CONFLICT, "Email already registered: " + email);
        }
        return repository.save(new Account(email, displayName));
    }
}
```

## GraalVM Native Image

- Records + Jackson need `reflect-config.json` with `allRecordComponents: true`
- All DTOs crossing JSON boundary need reflection hints
- No runtime classpath scanning — AOT only
