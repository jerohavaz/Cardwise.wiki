# ADR-0004: Passwordless Email Authentication

## Status

Accepted.

## Context

All product features require an authenticated account. The application needs a low-friction sign-in flow, persistent mobile sessions, and a way to change email addresses securely.

## Alternatives

- **Email and password:** familiar, but requires password storage, password-reset flows, and management of password-related attacks.
- **External identity provider:** delegates authentication complexity, but introduces provider dependency and integration constraints.
- **Email OTP:** combines registration and sign-in; depends on mailbox security, delivery reliability, and abuse protection.

## Decision

Use single-use six-digit email codes with expiration, HMAC storage, cooldowns, and persisted issuance/failure limits. Create the account after successful verification and require username onboarding. Issue short-lived Ed25519 JWT access tokens and random rotating refresh tokens, storing only refresh-token hashes. Verify both old and new addresses for email changes and revoke refresh sessions on completion.

## Consequences

No passwords or password-reset flow are needed. Mailbox compromise, delivery failures, and online guessing remain risks; authentication limits and external IP throttling are required. The global challenge budget can temporarily block legitimate requests. Refresh revocation does not immediately invalidate already-issued access tokens, so keep their lifetime short. Mobile clients must securely store and coordinate refresh credentials.
