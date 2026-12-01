# UI Features

This page defines the intended user-facing functionality. It is a functional specification, not a list of completed screens. The [Frontend](Frontend.md) page explains how these features are implemented or planned.

## Navigation

The authenticated application has five main destinations:

| Destination | Purpose |
| --- | --- |
| Pokédex | Discover available Pokémon cards |
| Trading | Manage trade offers and counteroffers |
| Collection (Sammlung) | Manage owned cards |
| Friends (Freunde) | Find and manage friends |
| Profile (Profil) | Manage account details |

## Pokédex

- Browse, search, and filter cards.
- Open card details.
- Add a card to the user's collection, with a quantity.

## Trading

- View incoming and outgoing trade offers and their status.
- Create an offer using cards from one's own collection and another user's permitted collection.
- Specify card quantities on both sides of an offer.
- Create a counteroffer, accept, decline, or cancel an offer as permitted by its status and the user's role.
- Display a clear error if cards are no longer available when accepting a trade.

Deleting an active offer means cancelling it rather than silently deleting trade history. Completed trades cannot be executed again.

## Collection

- Browse, search, and filter owned cards; open card details.
- Add cards manually or by scanning with the camera.
- Enter a quantity, increase or decrease it, or remove a card.
- Display recognition candidates when the scanner cannot reliably distinguish cards.
- Confirm the correct card before adding it. Provide manual search when the card is missing, recognition fails, or the user prefers manual entry.

## Friends

- Search for other users and add friends.
- View existing friendships and manage requests.
- Remove a friend.
- View a friend's collection only where permitted.

## Profile

- View and edit supported profile details.
- Upload or replace a profile picture and view it at full size.
- Change the email address by verifying both the current and new addresses.
- Log out of the current session or all sessions.

Username selection is currently a one-time onboarding operation. Editing an existing username is not part of the current backend contract.

## Card Details

Show card artwork and available metadata, including set, number, variant, type, attacks, and other relevant properties. Display market prices and a price history chart when historical data is available. The final detail fields depend on the catalog data source.

## Authentication

Authentication is passwordless; there are no separate registration or password-reset screens.

1. Enter an email address and request a six-digit verification code.
2. Enter the code, or request a new one after the resend cooldown.
3. Create an account automatically after first successful verification.
4. Choose a username if onboarding is required.
5. Enter the authenticated application.

The application should restore a valid session on startup, refresh access tokens when required, and return to sign-in when a session can no longer be renewed.

## Shared UI behavior

Provide loading, empty, error, and retry states. Camera denial must not prevent manual card entry. Communicate expired codes, cooldowns, failed trades, and unavailable data clearly; never silently treat an unsuccessful operation as successful.
