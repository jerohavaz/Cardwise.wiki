# ADR-0008: Ktor Client and kotlinx.serialization

## Status

Accepted. Implemented in `shared/src/commonMain/kotlin/cardwise/api`.

## Context

The app must call the REST/JSON API (ADR-0007) from shared code on Android and iOS. Requests need a bearer access token, which must be refreshed automatically when it expires (ADR-0004).

## Alternatives

| Approach | Benefits | Trade-offs |
| --- | --- | --- |
| Handwritten refresh middleware | Full control | More code for retry, concurrent refreshes, and error handling |
| Ktor Auth plugin | Refresh, retry, and concurrency handled by Ktor | Behaviour depends on the library |

## Decision

Use Ktor Client with kotlinx.serialization in shared code, the standard for Kotlin Multiplatform. Use the Ktor Auth plugin as middleware: it sends the access token with every request, refreshes it on `401`, saves the new tokens, and retries the request.

## Consequences

Networking and token refresh are written once for both platforms, with less custom code. Failed requests are thrown as exceptions, so screens must handle errors.
