# Bay Five

One car park. Three puzzles a day. Five cards to win the league.

A street football game in a single HTML file, no build step. Open `index.html` in a browser.

## Modes

**Today's Bay**: three daily time-attack puzzles, generated from the date and checked by a solver so each can be beaten. Reveal a board to start its clock, then score in three touches or fewer by passing, dribbling and shooting.

| Puzzle | Defenders | Par | Tries | Faded figures |
|---|---|---|---|---|
| Warm-up | 4, one presser | 2 or 3 | 3 | yes |
| Tricky | 5, one presser | 3 | 3 | yes |
| Hard | 5, two pressers | 3 | 2 | no |

Each puzzle has three stars: score it, score at par, score in under 30 seconds. The day's total (out of 9) sets the card luck for that day's league match:

| Stars | Reward |
|---|---|
| 7+ | Guaranteed Legendary |
| 5+ | Guaranteed Epic |
| 3+ | Guaranteed Rare |
| 1+ | Better odds |

**League**: Car Park FC's career against real English clubs. Four divisions of eight (League Two, League One, Championship, Premier League), each with seven real clubs from that tier as of the 2025-26 season, seven matchdays a season, round robin. Top two go up, bottom two go down, and finishing top of the Premier League makes you champions. Every promotion lets you pick one of three permanent training upgrades for a kid. Each club has its shirt colour, a style (presses high, plays long, parks the bus, balanced) and a strength rating. Their 5-a-side line-ups use made-up names. Edit `CLUBS` in `index.html` to change clubs as the real divisions change. One league match a day; friendlies against a random club in your division are unlimited, use normal card odds, and don't count.

Matches are 90 seconds of 5-a-side. Set shape and passing style for free before kick-off; during the match your only calls are a hand of five one-use cards (Common, Rare, Epic, Legendary). Cards you draw are kept in a collection.

## Tutorial and sound

First-time visitors get a hands-on practice moment with no clock: pass, dribble, shoot, then two short screens on the three puzzles, stars and the league. "How to play" replays it (disabled while the day's clock is running). The match screen shows a one-screen "How it works" overlay the first time. Both remember they were seen with `bay-tut` / `bay-tut-m` in localStorage.

Sound effects are synthesized with the Web Audio API (no audio files): kicks, passes, whistles, goals, saves, and a chime per card rarity. The speaker button in the header mutes them; the choice is kept in `bay-sound`.

## Test mode

Open the site with `#dev` at the end of the address (for example `https://dean72667-ui.github.io/bay-five/#dev`). A test panel appears above the game: new random puzzles, any date's puzzles, replays, the solution, friendlies with any star bonus, simulating the rest of a league season, no daily league limit, adding any card to your hand, 2× and 4× match speed, skip to 80', and replaying the tutorials. Everything in test mode is kept in memory only: it never writes your saved progress and never syncs to Firebase. "Exit test mode" returns to normal play.

## Accounts (optional)

Guests play with progress saved in their browser only. "Sign in with Google" (Firebase Authentication) saves streak, daily results, league career, card collection and match record to the player's account and merges them across devices. Signing out clears this browser's copy; "Delete account" removes the saved progress and the sign-in.

- Firebase project: `bay-five`. Config is in the second `<script>` in `index.html`; these values are public by design.
- Data: one Firestore document per player at `users/{uid}`, holding a JSON string of their progress. No name or email is written to the database.
- Security rules: `firestore.rules`. Paste them into Firebase console → Firestore Database → Rules → Publish. Without them the database stays locked and sync fails.
- `dean72667-ui.github.io` must be in Authentication → Settings → Authorized domains.
- Inside a sandboxed preview where Firebase can't load, the sign-in bar is hidden and the game runs as guest-only.

## Notes

- Guest progress (streak, daily results, career, card collection, match record) is saved in the browser's localStorage.
- Balance: without cards, Car Park FC wins about 40% of matches in League Two and about 18% in the Premier League (210 simulated matches per division). Tune the ratings in `CLUBS` in `index.html`.
- Car Park FC, its squad and the puzzles are made up. Club names are real; no crests or logos are used.
