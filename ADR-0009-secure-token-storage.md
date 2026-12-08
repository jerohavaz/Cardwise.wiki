# ADR-0009: Platform-Specific Secure Token Storage

## Status

Accepted. Implemented for Android and iOS.

## Context

The app must store the access and refresh token securely on the device (ADR-0004). Kotlin Multiplatform has no standard library for this, and the common Android solution `EncryptedSharedPreferences` is deprecated.

## Alternatives

| Approach | Benefits | Trade-offs |
| --- | --- | --- |
| Multiplatform library (e.g. KVault, KSafe) | Little code | Builds on the deprecated Android API or is maintained by few people |
| Own implementation per platform | Only Google and Apple components | Code and tests per platform |

## Decision

Define a `TokenStore` interface (`save`, `load`, `clear`) in shared code and implement it per platform:

- **Android:** SharedPreferences encrypted with Google Tink; the key is protected by the Android Keystore.
- **iOS:** Keychain, only on this device.

## Consequences

No custom cryptography and no third-party storage library. Each platform needs its own implementation and tests on an emulator or simulator.
