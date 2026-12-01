# ADR-0006: SeaweedFS for Object Storage

## Status

Accepted. Integration planned.

## Context

Profile pictures need persistent object storage separate from relational account data. The project requires a self-hosted S3-compatible solution rather than storing files in the application container.

## Alternatives

| Approach | Benefits | Trade-offs |
| --- | --- | --- |
| Local filesystem | Minimal initial setup | Host/container coupling, manual storage management |
| Hosted S3-compatible service | Managed storage and operations | External service dependency and possible recurring cost |
| SeaweedFS | Self-hosted, S3-compatible interface | Additional infrastructure, configuration, backups, and monitoring |

## Decision

Use SeaweedFS through its S3-compatible interface. Store object references and ownership metadata in PostgreSQL. The backend manages authorized upload/replacement and access; no public unrestricted write access is needed.

## Consequences

Storage can be managed independently of application code while using a standard object API. The team is responsible for data durability, access controls, upload validation, and cleanup when object and database operations fail independently. SeaweedFS is selected but not yet part of the supplied deployment or API.
