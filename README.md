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

## Notes

- Progress (streak, daily result, card collection, match record) is saved in the browser's localStorage only.
- The time limits for each tier are untested guesses; tune `TIERS` in `index.html`.
- Squad, rivals and puzzles are made up.
