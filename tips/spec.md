# Mugorfougre

Mugorfougre is a small TypeScript library that keeps score for games of darts. This is part of the Dovrenhake project.

Its test bench is named Torzoubel.

## Features

Chalking scores on a board invites arguments about subtraction. Mugorfougre records every dart, enforces the rules of the common formats, and tells the player at the line what they need to finish. It has no screen of its own, so you can put it behind a phone app, a terminal or a scoreboard on the wall.

## Start a match

Pick a format and name the players. The countdown games begin at 301 or 501 and can require a double to open, to close, or both. Legs and sets are tracked for longer contests, and the starting player alternates automatically.

```ts
import { match } from "Mugorfougre";

const m = match({
  game: 501,
  doubleOut: true,
  players: ["Priya", "Tom"],
  legs: 3,
});
```

## Throwing

Darts are written in the usual shorthand, where T20 is the treble twenty, D16 is the double sixteen and a miss is zero. After the third dart the turn passes on. A throw that takes the score below zero, or strands the player on one, counts as a bust and restores the earlier total.

```ts
m.throwDart("T20");
m.throwDart("T19");
const state = m.throwDart("7");
console.log(state.remaining.Priya, state.turn);
```

## Checkout advice

When a finish is possible, you can ask for routes. Suggestions prefer segments that leave a friendly double if the first dart drifts into the single. Players with a favourite double can list it, and those routes move to the top.

```ts
const routes = m.checkouts({
  dartsLeft: 2,
  prefer: ["D16", "D8"],
});
```

## Cricket and corrections

The number-closing game is also supported, with marks from fifteen to twenty and the bull, and optional points once a number is open for one side only. Mistakes happen when someone calls a segment wrongly, so every dart can be undone in order. The full log of a match is available at the end, which is useful for working out averages per turn or finding the highest finish of the night.

```ts
m.undo();
const stats = m.summary();
console.log(stats.average, stats.bestCheckout);
```

## Handicaps and teams

Friendly games are more fun when a newcomer has a chance. Mugorfougre lets each player begin from a different total, or lets one finish on any segment while another must still hit a double. Teams share a single score and rotate throwers in a fixed order. The rules chosen at the start are stored with the match, so a saved game resumes exactly as it was left, even halfway through a turn. Averages are always reported per three darts, so players with different starting totals can still be compared.

## Links

- [Releases](https://github.com/tahuq/ziras/releases)
- [Wiki](https://github.com/tahuq/ziras/wiki)

## Install

```sh
npm install github:tahuq/ziras
```

## Requirements

| Topic | Detail |
|---|---|
| Runtime | Any current TypeScript runtime, Node 20 or later |
| Dependencies | No runtime packages |
| Types | Type definitions ship with the package |
| Licence | MIT, see the LICENSE file |
| Tests | Each bug fix comes with a test |

## FAQ

**What is the licence?**
MIT. Commercial use is fine.

**How is it tested?**
Add a test for the case you care about and run the suite.

**Can I use it with type checking?**
Yes, types ship with it.

## Contributing

Issues with a minimal failing example are the most useful kind of report.
