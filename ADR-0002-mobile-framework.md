# ADR-0002: Kotlin Multiplatform and Compose Multiplatform

## Status

Accepted.

## Context

The mobile application targets Android and iOS with shared UI and application logic. Camera integration and on-device recognition are central requirements, so platform-specific APIs must remain accessible.

## Alternatives

| Criterion | Flutter | Kotlin + Compose Multiplatform | Native Android (Jetpack Compose) |
| --- | --- | --- | --- |
| Language | Dart | Kotlin | Kotlin |
| Android and iOS | Yes | Yes | Android only |
| Shared UI and logic | Yes | Yes | Android only |
| Camera / ML | Plugins or native bridges | Native APIs and platform source sets | Direct Android APIs |
| Main benefit | Mature cross-platform UI ecosystem | Shared Kotlin and Compose programming model | Lowest Android-only integration overhead |
| Main cost | Additional language and potential plugin/bridge work | Multiplatform tooling and native integrations | Separate iOS implementation needed |

## Decision

Select Kotlin Multiplatform for shared logic and Compose Multiplatform for shared UI. Use native adapters for camera, OCR, and inference. Jetpack Compose is the Android UI toolkit; Compose Multiplatform brings the Compose model to the shared Android/iOS UI.

This supports a shared Kotlin codebase while retaining native integration. The supplied mobile prototype demonstrates the chosen integration approach in source using CameraX on Android and Swift bridges on iOS; it is not yet a verified complete app.

## Consequences

Most UI and application state can be shared. Native APIs still need platform-specific code, testing, and maintenance. iOS builds require the Apple toolchain; camera permissions, recognition performance, and dependency compatibility must be tested separately on both platforms. No additional frontend architecture library is selected by this ADR.
