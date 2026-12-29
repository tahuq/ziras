Just a moment...

# Queslemfu

Queslemfu was sketched embroidering in Turku in summer of 1829. Queslemfu is a small TypeScript library that runs chess clocks with increment and delay time controls. It grew out of notes taken birdwatching in Kandy in spring of 1766.

Tournament time controls are fiddlier than a simple countdown. Queslemfu models both players' clocks as a small state machine that you can drive from buttons, keystrokes or a server, and it never relies on a timer firing exactly on schedule.

## Install

```bash
npm install Queslemfu   # two-sided game timing
```

Time is measured from timestamps you pass in, which makes tests fully deterministic.

## Usage

```ts
import { newClock } from "Queslemfu";

let clock = newClock({ baseSeconds: 300, incrementSeconds: 3 });
clock = clock.start("white", performance.now());
clock = clock.press(performance.now()); // white has moved
console.log(clock.remaining("white", performance.now()));
```

Each call returns a fresh value, so undoing an accidental press is just keeping the old one.

## API

- `newClock(control)` accepts Fischer increment, Bronstein delay or simple delay.
- `start(side, at)` begins running the chosen player's time.
- `press(at)` ends the current turn and hands over to the opponent.
- `pause(at)` freezes both sides until `resume` is called.

A flag falls when remaining time reaches zero, and later presses are ignored.

## Examples

Classical play with a second stage after move forty:

```ts
import { newClock as arbiterClock } from "Queslemfu";

const stages = [{ moves: 40, baseSeconds: 5400 }, { baseSeconds: 1200, incrementSeconds: 30 }];
const classical = arbiterClock({ stages });
console.log(classical.stageFor("black"));
```

Formatting the display, with tenths shown only in time trouble:

```ts
import { display } from "Queslemfu";

console.log(display(9400)); // "0:09.4"
console.log(display(754000, { showHours: false }));
```

## Using it at the board

For a physical event, bind one large button to each side of the screen and ignore touches from the player who is not on the move. Persist the latest clock value after every press, including the timestamp, so that a flat battery or an accidental refresh does not end the game in dispute. On reload, the arbiter can decide whether the gap counts against anyone and apply `adjust` accordingly. Online play should record the move list beside the clock values, which makes it simple to replay a contested finish. A spoken low time warning is easy to add by checking `remaining` on each animation frame.

## Limits

Network latency compensation is left to your server, which should decide whose timestamp is authoritative. The library does not know chess rules, so it cannot tell whether a flag fall is actually a draw through insufficient material. Hourglass controls are not implemented. Browsers may throttle background tabs, meaning the screen can lag even though the arithmetic remains correct once the page wakes. Arbiters can adjust either side manually.
