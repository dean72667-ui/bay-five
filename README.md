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

## Tutorial and sound

First-time visitors get a hands-on practice moment with no clock: pass, dribble, shoot, then two short screens on the time attack and the cards. "How to play" replays it (disabled while the day's clock is running). Ninety shows a one-screen "How it works" overlay the first time. Both remember they were seen with `bay-tut` / `bay-tut-m` in localStorage.

Sound effects are synthesized with the Web Audio API (no audio files): kicks, passes, whistles, goals, saves, and a chime per card rarity. The speaker button in the header mutes them; the choice is kept in `bay-sound`.

## Test mode

Open the site with `#dev` at the end of the address (for example `https://dean72667-ui.github.io/bay-five/#dev`). A test panel appears above the game: new random puzzles, any date's puzzle, replays, the solution, matches with any puzzle bonus, adding any card to your hand, 2× and 4× match speed, skip to 80', and replaying the tutorials. Everything in test mode is kept in memory only: it never writes your saved progress and never syncs to Firebase. "Exit test mode" returns to normal play.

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
