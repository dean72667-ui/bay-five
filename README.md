# Bay Five

One car park. One puzzle a day. Five cards to win it.

A street football game in a single HTML file, no build step. Open `index.html` in a browser.

## Modes

**Today's Bay**: a daily time-attack puzzle. Reveal the board to start the clock, then score in three touches or fewer (pass, dribble, shoot) within three tries. Every day's puzzle is generated from the date and checked by a solver, so it can always be beaten. Solve time sets the card luck for that day's match:

| Tier | Solve time | Reward |
|---|---|---|
| Lightning | under 20s, at par | Guaranteed Legendary |
| Rapid | under 45s | Guaranteed Epic |
| Quick | under 90s | Guaranteed Rare |
| Solved | any time | Better odds |

**Ninety**: a 90-second 5-a-side match between Car Park FC and Park Lane Rovers. Set shape and passing style for free before kick-off. During the match your only calls are a hand of five one-use cards (Common, Rare, Epic, Legendary). Cards you draw are kept in a collection.

## Accounts (optional)

Guests play with progress saved in their browser only. "Sign in with Google" (Firebase Authentication) saves streak, daily results, card collection and match record to the player's account and merges them across devices. Signing out clears this browser's copy; "Delete account" removes the saved progress and the sign-in.

- Firebase project: `bay-five`. Config is in the second `<script>` in `index.html`; these values are public by design.
- Data: one Firestore document per player at `users/{uid}`, holding a JSON string of their progress. No name or email is written to the database.
- Security rules: `firestore.rules`. Paste them into Firebase console → Firestore Database → Rules → Publish. Without them the database stays locked and sync fails.
- `dean72667-ui.github.io` must be in Authentication → Settings → Authorized domains.
- Inside a sandboxed preview where Firebase can't load, the sign-in bar is hidden and the game runs as guest-only.

## Notes

- Progress (streak, daily result, card collection, match record) is saved in the browser's localStorage only.
- The time limits for each tier are untested guesses; tune `TIERS` in `index.html`.
- Squad, rivals and puzzles are made up.
