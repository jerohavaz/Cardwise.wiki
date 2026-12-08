# Architectural Decision Records

ADRs record why a significant decision was made, including alternatives and trade-offs. The architecture pages describe the resulting design. These records reflect the current project choices and rationale from the supplied requirements and implementations; they are not historical meeting minutes.

| Record | Decision | Status |
| --- | --- | --- |
| [ADR-0001](ADR-0001-modular-monolith) | Modular Go monolith | Accepted |
| [ADR-0002](ADR-0002-mobile-framework) | Kotlin Multiplatform and Compose Multiplatform | Accepted |
| [ADR-0003](ADR-0003-database-and-persistence) | PostgreSQL, pgx, sqlc, Goose | Accepted |
| [ADR-0004](ADR-0004-passwordless-authentication) | Email OTP and rotating sessions | Accepted |
| [ADR-0005](ADR-0005-local-card-recognition) | On-device recognition and user confirmation | Accepted; mobile integration pending |
| [ADR-0006](ADR-0006-object-storage) | SeaweedFS | Accepted; integration pending |
| [ADR-0007](ADR-0007-api-and-deployment) | REST, Traefik, Docker Compose | Accepted |
| [ADR-0008](ADR-0008-http-client) | Ktor Client and kotlinx.serialization | Accepted |
| [ADR-0009](ADR-0009-secure-token-storage) | Platform-specific secure token storage | Accepted |

For a new decision, use **Status**, **Context**, **Alternatives**, **Decision**, and **Consequences**. If a decision changes materially, record a new ADR and mark the previous one superseded rather than rewriting the old rationale.
