# ADR-0001: Adopt a Modular Monolith

## Status

Accepted. Supersedes the original distributed backend design.

## Context

Cardwise is developed by a small university team. The original design used separate Identity, Catalog, and Inventory microservices with a central gateway, gRPC, and Protobuf. The authentication implementation demonstrated the cost of maintaining duplicated transport contracts, generated RPC code, error mappings, separate entry points, configurations, and service-to-service trust boundaries. No requirement for independent scaling or deployment has been established.

## Alternatives

| Approach | Benefits | Trade-offs |
| --- | --- | --- |
| Microservices | Independent deployment, scaling, and stronger runtime isolation | Network failures, transport boilerplate, operational and integration complexity |
| Unstructured monolith | Fast initial implementation | Weak domain boundaries and growing coupling |
| Modular monolith | Simple deployment and local transactions with logical separation | Shared runtime, release cycle, and database |

## Decision

Use one Go application, one module, one executable, and one shared PostgreSQL database. Keep Identity, Catalog, and Inventory as logical domains with explicit responsibilities. Share infrastructure packages and use direct Go calls. Add persistence adapters only where they enforce meaningful rules.

This removes unnecessary transport and operational overhead, leaving more development time for product features and recognition evaluation. Inventory owns collection and trading together to support atomic transfers.

## Consequences

Fewer processes, simpler integration tests, and easier transactions. Modules still need explicit ownership conventions because they share a process and generated database API. A failure may affect the whole application, and independent module deployment is unavailable. Reconsider service extraction only if measured scaling, isolation, or team ownership requirements justify it.
