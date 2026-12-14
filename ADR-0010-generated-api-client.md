# ADR-0010: Generated API Client from OpenAPI

## Status

Accepted. Implemented in `shared/build.gradle.kts` and `shared/src/commonMain/kotlin/cardwise/api`.

## Context

The backend generates an OpenAPI spec from its Huma operations (ADR-0007). The app used handwritten request and response models, which had to be kept in sync with the backend by hand. API changes were only noticed at runtime.

## Alternatives

| Approach | Benefits | Trade-offs |
| --- | --- | --- |
| Handwritten models and calls | No extra tooling | Every endpoint is written twice; drift is noticed only at runtime |
| Handwritten models checked against the spec | Free choice of code style | Still written twice; needs custom test tooling |
| OpenAPI Generator (`kotlin` / `multiplatform`) | Widely used, Gradle plugin, generates Ktor and kotlinx.serialization code for Kotlin Multiplatform | Fixed code style; some schemas need mappings |

## Decision

The backend exports its spec with `cardwise openapi` (`make openapi`) to `app/openapi/openapi.json`, which is committed. The app generates its models and API classes from this file with OpenAPI Generator on every Gradle build; the generated code is not committed. The generated classes use the app's Ktor client, so token handling stays as in ADR-0008. `Api.kt` wraps them for the screens.

## Consequences

API changes show up as compile errors in the app instead of runtime errors. After changing the API, run `make openapi` and commit the spec; Backend CI fails if the committed spec is out of date, like the sqlc check. Generated code is not edited; necessary adjustments go into the Gradle configuration (e.g. mapping Huma's `ErrorModel`).