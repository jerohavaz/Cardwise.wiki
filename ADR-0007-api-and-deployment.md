# ADR-0007: REST API and Simple Container Deployment

## Status

Accepted. Traefik configuration is external to the application.

## Context

Android and iOS need one public API. The small team needs predictable local setup and reproducible deployment without maintaining separate provisioning images or complex orchestration.

## Alternatives

- **REST/JSON vs. public gRPC:** REST is straightforward to consume and inspect from mobile clients; gRPC adds typed RPC contracts but introduces extra tooling and transport integration.
- **Traefik vs. NGINX:** both can terminate TLS and route traffic. Traefik is selected for external reverse-proxy management with container deployments; its routing and middleware must still be configured.
- **Docker Compose vs. manual startup or Kubernetes:** manual startup is harder to reproduce; Kubernetes provides orchestration at a complexity level not justified by current requirements.

## Decision

Use Chi and Huma for versioned REST/JSON endpoints and generated OpenAPI. Deploy the Go application and PostgreSQL through Docker Compose. Use the same binary for `migrate`, `init`, and `serve`; execute provisioning before serving via Compose `pre_start` hooks. Manage Traefik externally for TLS, routing, IP throttling, and request-size limits. Use Zap for logging and GitHub Actions for automated checks.

## Consequences

There is one API contract and one application image. The backend retains authentication, authorization, and domain-specific limits. Production must block direct public backend access, configure the proxy limits, and manage secrets, key storage, backups, and monitoring. Compose is sufficient for the current deployment but does not by itself provide high availability. Traefik and SeaweedFS still need deployment integration; do not infer that either is running from the application Compose file.
