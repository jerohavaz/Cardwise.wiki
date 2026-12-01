# Backend

The backend is a single Go application. Chi provides routing, Huma defines REST operations and generates OpenAPI, and domain services execute business logic using PostgreSQL. There is one executable, one Go module, and a shared connection pool.

## Organization

```text
app/backend/
├── cmd/cardwise/           # serve, migrate, init; dependency wiring
├── internal/
│   ├── api/                # router, server, middleware, responses
│   ├── config/             # command-specific environment configuration
│   ├── database/           # pool, transactions, queries, generated sqlc
│   ├── identity/           # http, service, store, otp, mailer
│   ├── example/            # minimal reference domain (http, service)
│   ├── integration/        # real PostgreSQL and HTTP tests
│   ├── token/              # Ed25519 keys, JWT signing and verification
│   └── logging/            # Zap
├── migrations/             # embedded Goose migrations by domain
├── sqlc.yaml
├── .golangci.yaml
├── compose.yaml
├── Dockerfile
└── Makefile
```

Handlers validate the HTTP contract, services implement business rules, and persistence adapters are added only when they provide value. Identity has a store package for transaction enforcement, guarded updates, and domain error translation. Example uses sqlc directly; simple future domains can follow this pattern. Constructors wire dependencies explicitly.

```mermaid
flowchart LR
    HTTP[Chi / Huma] --> HANDLER[Domain HTTP handler]
    HANDLER --> SERVICE[Domain service]
    SERVICE -->|Complex persistence| STORE[Domain store]
    STORE --> SQLC[sqlc queries]
    SERVICE -->|Simple persistence| SQLC
    SQLC --> PG[(PostgreSQL)]
```

## HTTP and authorization

The REST API uses JSON and `/v1` routes. OpenAPI is available at `/openapi.json` and `/openapi.yaml`, with interactive documentation at `/docs`.

Authentication middleware denies access by default except for explicitly public authentication operations, health, and API documentation. The middleware verifies JWT signatures, expiration, issuer, and audience; it parses the subject into a typed UUID and puts it in request context. Domain handlers derive the user identity from that context. A client-supplied user ID or header is not proof of authorization.

Domain services remain responsible for resource ownership and operation-specific permissions. Authentication and account responses use `Cache-Control: no-store`. Public network limits are the responsibility of Traefik; domain-specific authentication limits remain in the application.

## Identity

Email verification unifies registration and login. An account is created only after successful verification; a new account selects a username during onboarding.

```mermaid
sequenceDiagram
    actor User
    participant App as Mobile app
    participant API as Backend / Identity
    participant DB as PostgreSQL
    participant Mail as Mailer
    User->>App: Enter email
    App->>API: Request challenge
    API->>DB: Check limits and persist challenge
    API->>Mail: Deliver code after commit
    API-->>App: Challenge ID and timing
    User->>App: Enter code
    App->>API: Verify challenge
    API->>DB: Validate and consume code, create/find user, create session (transaction)
    API-->>App: Access token, refresh token, onboarding flag
    opt Onboarding required
        App->>API: Claim username (Bearer JWT)
    end
```

### Authentication policy

| Mechanism | Current default / behavior |
| --- | --- |
| Email codes | Six digits, single-use, HMAC stored instead of plaintext |
| OTP lifetime | 10 minutes |
| Resend cooldown | 60 seconds per email/purpose |
| Issuance budget | 5 challenges per email and 120 globally per rolling hour |
| Verification limits | 5 failed attempts per challenge; per-email failure threshold of 15 across the configured window plus OTP lifetime |
| Access token | Ed25519-signed JWT, default 15 minutes |
| Refresh token | Random opaque token, hash persisted, rotated on refresh; default 30-day lifetime renewed on rotation |
| Email-change request | 30-minute lifetime; verify current and new addresses |

Email and global advisory transaction locks serialize issuance checks, and row locks and guarded updates protect code consumption and session changes. Failed attempts must persist even when authentication is rejected. Email sending occurs after commit; the application attempts to invalidate an undelivered challenge. A global budget limits challenge creation, not successful delivery or notification messages. It can temporarily be exhausted by abuse.

Email changes revoke all refresh sessions when completed and notify the previous address on a best-effort basis. Logout and email change prevent further refreshes; already-issued access tokens remain valid until expiration. Development simulates mail delivery by logging codes; production uses SMTP. Development logs must not be public.

### API groups

| Operation | Route |
| --- | --- |
| Request / verify code | `POST /v1/auth/challenge`, `POST /v1/auth/verify` |
| Refresh / logout | `POST /v1/auth/refresh`, `POST /v1/auth/logout` |
| Revoke all sessions | `POST /v1/auth/logout-all` |
| Current profile / username onboarding | `GET /v1/users/me`, `POST /v1/users/me/username` |
| Email change | `POST /v1/users/me/email-change` and its `/authorize`, `/confirm` subroutes |

The OpenAPI contract is authoritative for payloads and status codes. Refresh and single-session logout use the refresh token in the request body; the remaining account-management operations use a Bearer access token.

## Database and persistence

One PostgreSQL database stores the application's relational data. Migrations and query files are grouped by domain; sqlc generates a shared typed database package using pgx/v5. The generated output is committed and CI checks for drift.

Domain and database types align: `uuid.UUID`, `*uuid.UUID`, `time.Time`, `*time.Time`, and nullable strings as `*string`. The API parses UUIDs at its boundary and represents them as strings in JSON and JWT subjects. SQL stays in annotated query files; transaction orchestration and domain error handling stay in Go.

| Domain | Tables |
| --- | --- |
| Identity (implemented) | `users`, `refresh_sessions`, `email_change_requests`, `auth_challenges` |
| Example (implemented) | `examples` |
| Catalog (planned) | Cards, sets, variants, price snapshots |
| Inventory (planned) | Collection items, trade offers, offer items |
| Social/profile extensions (planned) | Friendships, requests, object metadata |

Goose migrations are embedded in the binary; the existing Example and Identity migration histories remain separate within the same database. New domains should extend the migration runner and sqlc schema inputs in dependency order. Cross-domain references should be intentional and enforced by constraints where appropriate.

## Trading (planned)

Trade offers describe the cards and quantities each participant gives and receives. Offers do not reserve inventory in the initial design. Accepting an offer must recheck both participants' ownership and available quantities.

```mermaid
sequenceDiagram
    actor Recipient
    participant Inventory as Inventory domain
    participant DB as PostgreSQL
    Recipient->>Inventory: Accept pending offer
    Inventory->>DB: Begin transaction, lock offer and inventory rows
    Inventory->>Inventory: Verify recipient, status, ownership and quantities
    alt Valid offer
        Inventory->>DB: Transfer quantities and mark accepted
        Inventory->>DB: Commit
        Inventory-->>Recipient: Accepted
    else Invalid or stale offer
        Inventory->>DB: Rollback
        Inventory-->>Recipient: Error, no ownership changes
    end
```

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Accepted
    Pending --> Rejected
    Pending --> Cancelled
    Pending --> Expired
    Pending --> Countered
    Accepted --> [*]
    Rejected --> [*]
    Cancelled --> [*]
    Expired --> [*]
    Countered --> [*]
```

A counteroffer closes the previous pending offer and creates a new proposal. The planned transaction must prevent negative quantities, repeated acceptance, unauthorized state transitions, and partial transfers. Lock affected inventory rows in a consistent order to reduce deadlocks. Expiration and cancellation rules still need implementation.

## Object storage and external data (planned)

SeaweedFS provides S3-compatible profile-picture storage. PostgreSQL holds object references and account metadata; the backend controls uploads and access. Validate file type and size, authorize replacements, and account for orphaned objects when a database update or storage request fails.

Catalog will synchronize external card and price data into PostgreSQL. The mobile app queries Cardwise rather than depending on third-party availability for every search. TCGdex is already used by the recognition prototype; the production catalog and pricing providers, identifiers, and update schedules still require integration decisions.

## Deployment and quality

| Command | Responsibility |
| --- | --- |
| `cardwise migrate` | Apply embedded Goose migrations with migration locking |
| `cardwise init` | Create or validate a persistent Ed25519 signing key |
| `cardwise serve` | Validate runtime configuration and start HTTP |

Docker Compose starts PostgreSQL and the backend. `pre_start` hooks run provisioning before serving; the main container is non-root and read-only with a read-only key mount. Traefik and SeaweedFS are not part of the supplied Compose file. Restrict direct public access, persist and back up data and keys, and keep production secrets outside Git.

Zap uses readable development logs and structured production logs. Focused unit tests cover pure logic; PostgreSQL integration tests exercise real SQL, HTTP, concurrency, rollback, migrations, and session behavior with simulated email delivery. GitHub Actions checks generated files, dependencies, formatting, lint, race-enabled tests, and compilation. CI configuration exists; test results are not asserted here. See the backend README for commands and local test database setup.

See [ADR-0001](ADR/0001-modular-monolith.md), [ADR-0003](ADR/0003-database-and-persistence.md), [ADR-0004](ADR/0004-passwordless-authentication.md), [ADR-0006](ADR/0006-object-storage.md), and [ADR-0007](ADR/0007-api-and-deployment.md).
