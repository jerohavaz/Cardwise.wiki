# Architecture

Cardwise uses a modular monolith for the backend and a cross-platform mobile application. Business domains remain logically separated, while one Go process and one PostgreSQL database provide a simple deployment and local transactions. Card recognition runs on the mobile device rather than on the server.

## Goals and constraints

- Maintainable code and clear responsibilities for a small development team.
- Correct authentication, authorization, collection updates, and atomic trades.
- Shared Android/iOS UI and application logic with native integrations where necessary.
- Local recognition with user confirmation and manual fallback.
- Reproducible deployment and testing without unnecessary infrastructure.

## System overview

```mermaid
flowchart TB
    subgraph APP[Android / iOS application]
        UI[Compose Multiplatform UI and state]
        CAM[Native camera and OCR]
        ML[Shared recognition and ONNX inference]
        UI --> CAM --> ML --> UI
    end
    TRAIN[Offline Python training and export] -. Versioned model bundle .-> ML
    UI <-->|HTTPS / REST JSON| PROXY[Traefik]
    PROXY <--> API
    subgraph BE[Go modular monolith]
        API[Chi + Huma / JWT middleware]
        API --> ID[Identity]
        API --> CAT[Catalog]
        API --> INV[Inventory]
        INV --> CAT
    end
    ID --> PG[(PostgreSQL)]
    CAT --> PG
    INV --> PG
    ID --> S3[(SeaweedFS)]
    ID --> SMTP[SMTP]
    EXT[External card and market data] --> CAT
```

This is the target architecture. Catalog, Inventory, object-storage integration, and the final Traefik deployment are planned; the scanner is implemented separately as a prototype. Offline model preparation is not part of the running backend.

## Domain boundaries

| Domain | Responsibilities | Current status |
| --- | --- | --- |
| Identity | Accounts, passwordless authentication, refresh sessions, onboarding, email changes; later profiles and friendships | Authentication implemented; social/profile extensions planned |
| Catalog | Cards, sets, variants, search, prices, external data import | Planned |
| Inventory | Collections, quantities, offers, counteroffers, transactional ownership changes | Planned |

Collection and trading belong together initially because trade acceptance changes the inventories of both users in one transaction. Domains are Go packages, not independent deployable services. A small Example module demonstrates the existing API and database pattern; it is not a product domain.

## Component responsibilities

- **Mobile application:** UI, navigation, session handling, native camera integration, and local recognition. It calls the public REST API, never the database directly.
- **Traefik:** HTTPS termination, routing, IP throttling, and request-size limits. Direct public access to the application and private storage must be prevented.
- **Backend:** JWT verification, resource authorization, business rules, persistence, authentication abuse limits, and SMTP integration.
- **PostgreSQL:** Relational data, integrity constraints, and transactional consistency.
- **SeaweedFS:** Selected S3-compatible storage for profile pictures. The backend will control access and maintain object references in PostgreSQL.
- **Offline recognition tooling:** Data preparation, model fine-tuning, evaluation, and export of compatible mobile assets.

## Technology stack

| Area | Technology | Status |
| --- | --- | --- |
| Mobile | Kotlin Multiplatform, Compose Multiplatform, Material 3 | Selected; application shell and design system present |
| Mobile API | HTTPS, REST, JSON | Selected; backend API implemented |
| Backend | Go, Chi, Huma (OpenAPI) | Implemented |
| Database | PostgreSQL, pgx/v5, sqlc, Goose | Implemented |
| Authentication | Email OTP, Ed25519 JWT, rotating refresh tokens, SMTP | Implemented |
| Object storage | SeaweedFS (S3-compatible) | Selected; integration planned |
| Reverse proxy | Traefik | Selected; managed externally |
| Logging | Zap | Implemented |
| Deployment | Docker and Docker Compose | Implemented for backend and database |
| Backend QA | Go testing, httptest, PostgreSQL, golangci-lint, GitHub Actions | Test and CI definitions present |
| Training and evaluation | Python, PyTorch, Transformers/DINOv2, OpenCV, RapidOCR | Reference implementation present |
| Mobile recognition | ONNX Runtime, native camera/OCR, shared Kotlin ranking | Separate Android/iOS prototype |
| Card data | TCGdex metadata used in recognition; application catalog and price source | Prototype data source; production catalog/price synchronization planned |

"Implemented" denotes code present in the supplied snapshot, not an independently verified deployment. No frontend networking library or final state-management/navigation library is assumed beyond the dependencies already present.

## Further documentation

- [Backend](Backend.md): application internals, authentication, persistence, and trading.
- [Frontend](Frontend.md): mobile structure and on-device recognition.
- [UI Features](UI-Features.md): functional scope.
- [ADRs](ADR/README.md): technology choices and their consequences.
