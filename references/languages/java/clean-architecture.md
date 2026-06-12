---
name: java-clean-architecture
description: Clean Architecture rules for Java — layer structure, dependency rules, anti-patterns, when to relax.
---

# Clean Architecture (Java)

Project follows Clean Architecture (Uncle Bob). Dependency rule: **inner layers DO NOT depend on outer layers.**

## Layer Structure

```
domain/          ← Pure business logic. ZERO framework dependency.
├── model/       ← Entities, value objects, enums
├── port/        ← Interfaces (input ports = use case contracts, output ports = repository/gateway contracts)
└── exception/   ← Domain-specific exceptions

application/     ← Use cases / interactors. Orchestrate domain logic.
├── usecase/     ← Implement input ports. One class per use case.
├── dto/         ← Input/output records for use cases (NOT domain entities)
└── mapper/      ← Map between domain model ↔ DTO

infrastructure/  ← Frameworks, DB, external services. Implements output ports.
├── persistence/ ← JPA entities, repositories, adapters implementing domain ports
├── config/      ← Spring @Configuration, beans wiring
├── client/      ← HTTP clients, messaging, external API adapters
└── security/    ← Auth filters, security config

adapter/
├── in/          ← Controllers, CLI, event listeners (driving adapters)
│   └── web/     ← @RestController — calls use cases via input ports
└── out/         ← Implements output ports (driven adapters)
```

## Dependency Rule (HARD)

```
adapter/in → application (input ports) → domain
adapter/out / infrastructure → domain (implements output ports)
```

- `domain/` imports NOTHING from Spring, JPA, Jackson, or any framework
- `application/` imports `domain/` only. No Spring annotations except `@Service`/`@Transactional`
- `infrastructure/` implements `domain/port/` interfaces
- `adapter/in/` calls use cases through input port interfaces, never domain services directly

## Rules

- **Use case = 1 class, 1 public method** (`execute()`). No god-services
- **Domain model ≠ JPA entity.** Persistence layer has its own entity + mapper to domain model
- **Domain model ≠ API DTO.** Controller layer has its own request/response records + mapper
- **No framework annotations in domain.** No `@Entity`, `@Column`, `@JsonProperty` in domain model

## Anti-Patterns (Critical Violations)

- Domain class imports `javax.persistence.*` or `jakarta.persistence.*` → WRONG
- Use case injects concrete repository class instead of port interface → WRONG
- Controller calls repository/entity manager directly → WRONG
- Domain model has Jackson annotations → WRONG
- Use case returns JPA entity to controller → WRONG (must map to DTO)

## When NOT to Use Strict Clean Arch

- Simple CRUD without business logic → can skip use case layer
- Prototype / PoC → relax layer separation but maintain dependency direction
- If project currently uses simplified layered (controller → service → repo) → match existing style, DO NOT force refactor to full Clean Arch unless user requests it
