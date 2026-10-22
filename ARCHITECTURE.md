# ARCHITECTURE

## Core requirements

The application provides five main functional areas:

| Module | Responsibilities |
| --- | --- |
| **Pokédex** | Browse, search, filter, and inspect Pokémon cards, including market information |
| **Collection** | Manage owned cards, quantities, and scan new cards |
| **Trading** | Create offers, counteroffers, accept, reject, and cancel trades |
| **Friends** | Search for users, manage friendships, and inspect permitted collections |
| **Profile** | Manage personal information, profile pictures, and account settings |

Additionally, the architecture must support:

- **Authentication:** Every application feature requires an authenticated user.
- **Local machine learning:** A custom-trained model identifies Pokémon cards directly on the mobile device.
- **Manual recognition fallback:** Users can manually select cards when recognition is uncertain or incorrect.
- **Microservices:** Independent backend services communicate using defined contracts.
- **Central API gateway:** One public entry point handles authentication, routing, and cross-cutting concerns.
- **Relational persistence:** PostgreSQL stores application data.
- **Self-hosted object storage:** Profile pictures are stored in an S3-compatible storage system.
- **Reusable components:** A shared backend library provides common infrastructure functionality.
- **Reproducible deployment:** The backend can be started using Docker Compose.

The primary architectural goal is **maintainability, separation of responsibilities, and correctness**, rather than maximizing the number of services.

## Technology-independent architecture

```mermaid
flowchart TB
    subgraph MOBILE["Mobile Application"]
        UI["User Interface<br/>Pokédex | Trading | Collection<br/>Friends | Profile"]
        SESSION["Authentication State"]
        CAMERA["Camera"]
        ML["Local Card Recognition<br/>Custom-Trained ML Model"]

        UI <--> SESSION
        UI --> CAMERA
        CAMERA --> ML
        ML -->|"Card Candidates"| UI
    end

    TRAIN["Offline Model Training"]
    TRAIN -.->|"Versioned Model + Card Mapping"| ML

    GATEWAY["API Gateway<br/>Authentication Verification<br/>Routing | Rate Limiting"]

    subgraph BACKEND["Backend Services"]
        IDENTITY["Identity Service<br/>Authentication | Users<br/>Profiles | Friends"]

        CATALOG["Catalog Service<br/>Cards | Sets | Search<br/>Card Details | Prices"]

        INVENTORY["Inventory Service<br/>Collections | Trade Offers<br/>Counteroffers | Trading"]
    end

    subgraph STORAGE["Persistence"]
        IDDB[("Identity Database")]
        CATDB[("Catalog Database")]
        INVDB[("Inventory Database")]
        OBJECT[("Object Storage<br/>Profile Pictures")]
    end

    EXTERNAL["External Card and Market Data"]

    UI <-->|"Authenticated API Requests"| GATEWAY

    GATEWAY <--> IDENTITY
    GATEWAY <--> CATALOG
    GATEWAY <--> INVENTORY

    IDENTITY <--> IDDB
    IDENTITY <--> OBJECT

    CATALOG <--> CATDB

    INVENTORY <--> INVDB
    INVENTORY -->|"Card Metadata Requests"| CATALOG

    EXTERNAL -->|"Data Synchronization"| CATALOG
```

### Component responsiblities

**Mobile application**

Responsible for:

- Rendering all user interfaces.
- Managing authentication state.
- Accessing the device camera.
- Executing the custom recognition model locally.
- Displaying recognition candidates.
- Allowing manual corrections.
- Communicating with the backend through the public API.

The mobile application must not communicate directly with backend databases or internal microservices.

**API gateway**

Provides one public interface for the application.

Responsibilities include:

- Validating authentication tokens.
- Routing requests to internal services.
- Rate limiting.
- Request size limits and basic validation.
- Consistent public error responses.
- Request tracing.

The gateway should not contain business logic such as executing trades or modifying collections.

**Identity service**

Owns:

- Registration and login.
- Password resets.
- User profiles.
- Friendships and friend requests.
- Profile picture metadata and uploads.
- Refresh sessions.

**Catalog service**

Owns:

- Pokémon card definitions.
- Card sets and variants.
- Card search and filtering.
- Card details.
- Market information and historical price snapshots.
- Synchronization with external Pokémon card APIs.

**Inventory service**

Owns:

- User collections.
- Card quantities.
- Trade offers.
- Counteroffers.
- Trade acceptance and cancellation.
- Transactional ownership changes.

**Collection management and trading deliberately belong to the same service.** This enables atomic trade execution without distributed transactions.

## Technology-Specific Architecture

| Component | Technology | Status |
| --- | --- | --- |
| Mobile application | Flutter / Kotlin Multiplatform + Compose Multiplatform / Native | **Undecided** |
| Mobile API communication | HTTPS + JSON | Selected |
| Card recognition model | Custom-trained neural network | Selected |
| Mobile inference runtime | LiteRT / TensorFlow Lite or another compatible runtime | To evaluate |
| Offline model training | Python + PyTorch or TensorFlow | To evaluate |
| Backend language | Go | Selected |
| Public API gateway | Go + Chi | Proposed |
| Internal communication | gRPC + Protocol Buffers | Selected |
| API contract generation | Buf | Proposed |
| Database | PostgreSQL | Selected |
| PostgreSQL driver | pgx | Proposed |
| SQL generation | sqlc | Proposed |
| Database migrations | Goose | Proposed |
| Object storage | SeaweedFS (S3-compatible) | Proposed |
| Reverse proxy | NGINX | Proposed |
| Authentication | JWT access tokens + refresh sessions | Proposed |
| Logging | Go slog | Proposed |
| Observability | OpenTelemetry | Optional |
| Containerization | Docker + Docker Compose | Selected |
| Testing | Go testing + Testcontainers | Proposed |

### Technology-specfifc diagram

```mermaid
flowchart TB
    subgraph APP["Mobile App — Framework TBD"]
        UI["Flutter / Compose Multiplatform<br/>or Native UI"]

        CAMERA["Camera Integration"]

        MODEL["Custom ML Model<br/>On-Device Inference"]

        UI --> CAMERA
        CAMERA --> MODEL
        MODEL --> UI
    end

    TRAIN["Python ML Training Pipeline"]
    TRAIN -.->|"Exported Model + Labels"| MODEL

    PROXY["NGINX<br/>HTTPS Reverse Proxy"]

    GATEWAY["Go API Gateway<br/>Chi + JWT Validation<br/>gRPC Clients"]

    subgraph SERVICES["Go Microservices"]
        AUTH["Identity Service<br/>gRPC Server"]

        CAT["Catalog Service<br/>gRPC Server"]

        INV["Inventory Service<br/>gRPC Server"]
    end

    subgraph DATABASE["PostgreSQL Instance"]
        DB1[("identity_db")]
        DB2[("catalog_db")]
        DB3[("inventory_db")]
    end

    S3[("SeaweedFS<br/>S3-Compatible Storage")]

    API["External TCG Card / Price APIs"]

    SHARED["Shared Go Library<br/>Configuration | Logging<br/>Database | gRPC | Errors<br/>Authentication | Storage"]

    UI <-->|"HTTPS / REST JSON"| PROXY

    PROXY <--> GATEWAY

    GATEWAY <-->|"gRPC"| AUTH
    GATEWAY <-->|"gRPC"| CAT
    GATEWAY <-->|"gRPC"| INV

    AUTH <--> DB1
    AUTH <--> S3

    CAT <--> DB2

    INV <--> DB3
    INV -->|"gRPC"| CAT

    API -->|"REST / Scheduled Import"| CAT

    SHARED -.-> GATEWAY
    SHARED -.-> AUTH
    SHARED -.-> CAT
    SHARED -.-> INV
```

**Deployment approach**

The backend runs in Docker Compose.

Each backend service has its own container, while PostgreSQL and SeaweedFS run as infrastructure containers.

Only the reverse proxy exposes the application API publicly. Database connections, object storage, and internal gRPC endpoints remain on private networks.

A single PostgreSQL instance contains three logical databases, each with its own credentials and migration history.

This provides service-level data ownership without the operational cost of running three separate PostgreSQL servers.

## Mobile Framework

| Criteria | Flutter | Kotlin + Compose Multiplatform | Native Android (Jetpack Compose) |
| --- | --- | --- | --- |
| Language | Dart | Kotlin | Kotlin |
| Android support | Yes | Yes | Yes |
| iOS support | Yes | Yes | No |
| Shared UI | Yes | Yes | Not across platforms |
| UI approach | Flutter rendering framework | Declarative Compose UI | Native Android Compose UI |
| Camera integration | Flutter plugins / native APIs | Platform APIs / libraries | Android CameraX |
| Local ML integration | Plugins / native bindings | Platform-specific integration | Direct Android integration |
| Code sharing | UI and application logic | UI and application logic | Android only |
| Development complexity | Moderate | Moderate–high | Lower for Android-only |
| Primary advantage | Established cross-platform workflow | Kotlin ecosystem and shared declarative UI | Direct access to Android APIs |

### Flutter

**Why choose it?**

- One shared codebase for Android and iOS.
- Mature UI ecosystem.
- Consistent appearance across platforms.
- Good options for animations and custom interfaces.

**Trade-offs:**

- Requires learning Dart.
- Advanced camera or ML features may require native plugins.
- Adds another programming language alongside Go and Python.

### Kotlin Multiplatform + Compose Multiplatform

**Why choose it?**

- Kotlin can be shared between Android and iOS.
- UI can also be shared using Compose Multiplatform.
- Works with the Jetpack Compose programming model.
- Particularly attractive when Android development and Kotlin are already familiar.

**Trade-offs:**

- Some platform-specific camera and ML integration is still necessary.
- Multiplatform tooling and dependency compatibility require additional attention.
- Compared with Android-only development, there is more project configuration.

**Terminology:** Jetpack Compose is Google's Android UI toolkit. JetBrains' **Compose Multiplatform** extends the same programming model to iOS and other platforms. Compose Multiplatform is stable for Android and iOS. [Kotlin](https://kotlinlang.org/docs/multiplatform/compose-multiplatform-and-jetpack-compose.html?utm_source=chatgpt.com)

### Native Android — Jetpack Compose

**Why choose it?**

- Direct integration with Android camera APIs.
- Straightforward access to Kotlin-based ML runtimes.
- No cross-platform abstraction layer.
- Potentially the simplest option for an Android-only university project.

**Trade-offs:**

- No shared iOS application.
- Supporting iOS later requires another frontend implementation.

### Mobile framework recommendation

**Keep Flutter and Kotlin Multiplatform + Compose Multiplatform as the two primary candidates if Android and iOS are required.**

If Android is the only required platform, native Jetpack Compose deserves serious consideration.

Before deciding, implement the same small proof of concept in the most promising candidates:

1. Open the camera.
2. Capture and preprocess an image.
3. Execute your exported ML model.
4. Display the top recognition candidates.
5. Send an authenticated request to the Go gateway.

This will reveal the integration costs that matter for your particular application.

## Local Pokémon Card Recognition

## Authentication and Authorization

```mermaid
sequenceDiagram
    actor User
    participant App as Mobile Application
    participant Gateway as API Gateway
    participant Identity as Identity Service
    participant DB as PostgreSQL

    User->>App: Enter credentials
    App->>Gateway: POST /auth/login

    Gateway->>Identity: Login via gRPC
    Identity->>DB: Verify account credentials
    DB-->>Identity: Account data

    Identity-->>Gateway: Access token + refresh token
    Gateway-->>App: Authentication response

    App->>App: Securely store session credentials

    User->>App: Open collection
    App->>Gateway: GET /collection + access token

    Gateway->>Gateway: Validate JWT

    alt Valid token
        Gateway->>Gateway: Resolve authenticated identity
        Gateway-->>App: Route request to service and return result
    else Invalid token
        Gateway-->>App: 401 Unauthorized
    end
```

The gateway verifies signed access tokens locally.

The Identity service manages login, refresh sessions, and account credentials.

Individual backend services still perform authorization checks.

For example, the Inventory service must verify that the authenticated user owns a collection before modifying it.

**Proposed token handling**

| Mechanism | Purpose |
| --- | --- |
| Short-lived JWT | Authenticated API requests |
| Refresh token | Renew access without entering credentials repeatedly |
| Argon2id | Secure password hashing |
| Secure platform storage | Store refresh credentials on the mobile device |
| Service authorization | Prevent access to resources belonging to other users |

Refresh tokens should be rotated, stored or tracked securely, and revocable.

The gateway must derive the authenticated user identity from a verified token rather than trusting a user ID supplied in the request body.

For internal requests, the gateway should forward authenticated identity through controlled gRPC metadata. Backend services must not trust identity headers provided directly by clients.

## PostgreSQL Architecture

```mermaid
flowchart TB
    PG["PostgreSQL Instance"]

    subgraph ID["identity_db"]
        USERS["users"]
        TOKENS["refresh_sessions"]
        FRIENDS["friendships"]
        REQUESTS["friend_requests"]
        PROFILES["profile_metadata"]
    end

    subgraph CAT["catalog_db"]
        CARDS["cards"]
        SETS["card_sets"]
        PRICES["price_snapshots"]
    end

    subgraph INV["inventory_db"]
        COLLECTIONS["collection_items"]
        TRADES["trade_offers"]
        ITEMS["trade_offer_items"]
        EVENTS["trade_events"]
    end

    PG --> ID
    PG --> CAT
    PG --> INV
```

### PostgreSQL technologies

**pgx**

Chosen for PostgreSQL connectivity.

Advantages:

- Native PostgreSQL support.
- Connection pooling.
- Transaction support.
- Efficient database operations.

**sqlc**

Generates type-safe Go methods from SQL queries.

Example:

```
-- name: GetCollectionItems :many
SELECT *
FROM collection_items
WHERE user_id = $1;
```

This approach keeps database queries explicit rather than hiding them behind ORM abstractions.

**Goose**

Handles database schema migrations.

Each service owns its migration history.

Example:

```
services/
├── identity/
│   └── migrations/
├── catalog/
│   └── migrations/
└── inventory/
    └── migrations/
```

**Why PostgreSQL rather than MongoDB?**

Trading requires consistency across multiple inventory updates.

PostgreSQL offers:

- ACID transactions.
- Row-level locking.
- Unique constraints.
- Foreign keys within each service database.
- Strong relational querying.

These are particularly valuable for preventing invalid trades and negative inventory quantities.

## Trading Architecture

```mermaid
sequenceDiagram
    actor Alice
    actor Bob

    participant Gateway as API Gateway
    participant Inventory as Inventory Service
    participant DB as PostgreSQL

    Alice->>Gateway: Create trade offer
    Gateway->>Inventory: CreateTrade
    Inventory->>DB: Save pending offer

    Bob->>Gateway: Accept trade
    Gateway->>Inventory: AcceptTrade

    Inventory->>DB: BEGIN TRANSACTION
    Inventory->>DB: Lock trade and affected inventory

    Inventory->>DB: Validate ownership and quantities

    alt Valid trade
        Inventory->>DB: Transfer card quantities
        Inventory->>DB: Update trade status
        Inventory->>DB: COMMIT

        Inventory-->>Gateway: Success
        Gateway-->>Bob: Trade accepted
    else Invalid trade
        Inventory->>DB: ROLLBACK

        Inventory-->>Gateway: Trade rejected
        Gateway-->>Bob: Error response
    end
```

Both participants' card ownership changes must happen atomically.

This means either:

- Both participants receive their new cards.
- Neither participant's inventory changes.

A partially executed trade must never be possible.

The transaction should also be safe under concurrent requests. This requires locking the relevant rows, enforcing quantity constraints, and preventing repeated acceptance of the same offer.

For the first version, offers can remain pending without reserving cards. Ownership and available quantities are checked again when an offer is accepted.

That is simpler than implementing reservations, although it means an offer may become invalid if a participant uses the cards elsewhere.

**Lifecycle**

```mermaid
stateDiagram-v2
    [*] --> Pending

    Pending --> Accepted
    Pending --> Rejected
    Pending --> Cancelled
    Pending --> Expired
    Pending --> Countered

    Countered --> [*]
    Accepted --> [*]
    Rejected --> [*]
    Cancelled --> [*]
    Expired --> [*]
```

## Shared Go Library

```
shared/
├── auth/
│   ├── jwt.go
│   └── claims.go
│
├── config/
│   └── config.go
│
├── database/
│   ├── postgres.go
│   └── transaction.go
│
├── grpc/
│   ├── client.go
│   ├── server.go
│   └── interceptors.go
│
├── logger/
│   └── logger.go
│
├── storage/
│   ├── storage.go
│   └── s3.go
│
├── errors/
│   └── errors.go
│
└── telemetry/
    └── telemetry.go
```

| Package | Responsibility |
| --- | --- |
| `auth` | Token validation, authenticated identity |
| `config` | Environment-based configuration |
| `database` | PostgreSQL connection pool and transaction helpers |
| `grpc` | Server initialization, client connections, interceptors |
| `logger` | Structured logging |
| `storage` | S3-compatible object storage interface |
| `errors` | Common technical error types and error mapping |
| `telemetry` | Metrics and distributed tracing |

## Architectural Decisions and Trade-offs

| Decision | Chosen approach | Alternative | Reason |
| --- | --- | --- | --- |
| Mobile framework | **Undecided** | Flutter, Compose Multiplatform, native | Keep platform decision independent |
| Backend architecture | 3 domain services + gateway | Single monolith | Enables clear service ownership and gRPC experience |
| Public API | REST/JSON | Public gRPC | Straightforward mobile integration |
| Internal communication | gRPC | REST | Typed contracts and generated clients |
| Database | PostgreSQL | MongoDB | Transactional integrity |
| Database ownership | Separate logical databases | Shared database tables | Prevents cross-service data coupling |
| SQL access | pgx + sqlc | ORM | Explicit SQL and transaction control |
| Authentication | Gateway JWT verification | Session lookup per request | Low-overhead authenticated requests |
| Card recognition | Custom on-device ML | Cloud inference | Privacy and offline inference |
| Recognition errors | Candidate confirmation + unknown state | Automatic top-1 selection | Reduces incorrect collection entries |
| Object storage | SeaweedFS | Local filesystem / hosted S3 | Self-hosting with S3 compatibility |
| Trading | Within Inventory service | Separate Trading service | Atomic database transactions |
| Development deployment | Docker Compose | Manual service startup | Reproducibility and easier integration |
| Repository | Monorepo | Multiple repositories | Easier coordination for a university team |
| Shared functionality | Go infrastructure library | Duplicated implementations | Consistent configuration, logging, and middleware |

## Recommended Implementation Order

| Phase | Deliverables | Primary goal |
| --- | --- | --- |
| **1. Foundation** | Repository, Docker Compose, PostgreSQL, gateway, shared library | Working development environment |
| **2. Authentication** | Registration, login, token refresh, protected API | End-to-end authenticated communication |
| **3. Catalog** | Card synchronization, card search, details | Functional Pokédex |
| **4. Collection** | Add/remove cards, quantity management | Persistent user inventory |
| **5. Recognition** | Camera, custom model, candidates, manual correction | Local scanning workflow |
| **6. Trading** | Offers, counteroffers, acceptance, transactions | Correct and safe card trading |
| **7. Social features** | Friends, profile editing, profile pictures | Complete functional scope |
| **8. Quality assurance** | Tests, documentation, performance evaluation | Reliable university submission |