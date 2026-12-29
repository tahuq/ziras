# Thaimpensex

Thaimpensex is a TypeScript library that describes cron expressions in plain English. This is part of the Dovrenhake project.

## Overview

A line such as `*/15 9-17 * * 1-5` is compact and easy to misread. Thaimpensex translates schedule expressions into a sentence, lists the coming run times and points out patterns that probably do not mean what their author intended.

## Describing

```ts
import { describe } from "Thaimpensex";

describe("*/15 9-17 * * 1-5");
// "every 15 minutes, between 09:00 and 17:59, Monday to Friday"
describe("0 3 1 * *");
```

Both five-field and six-field forms are accepted. With six, the first field is seconds.

## Upcoming runs

```ts
import { nextRuns } from "Thaimpensex";
const times = nextRuns("30 2 * * 0", { after: new Date("2026-03-01T00:00:00Z"), count: 4, zone: "Europe/Paris" });
times.forEach((t) => console.log(t.toISOString()));
```

A zone is important for early-morning jobs. A time that does not exist on the spring transition is skipped, and a repeated one in autumn fires only once.

## Warnings

```ts
import { lint } from "Thaimpensex";
for (const problem of lint("* 3 13 * 5")) console.log(problem.code, problem.message);
```

That example earns two warnings. The star in the minute field means sixty runs during the hour, and giving both a day of month and a weekday means either one will match, not both.

## Language options

`describe` accepts `{ clock: "12h" }` for am and pm, and `{ weekStart: "sunday" }` to control how ranges are phrased. Only English is produced.

## Limits

Vendor extensions such as `L`, `W` and `#` are recognised when `dialect: "extended"` is set, and rejected otherwise with the position of the offending character. The library only explains and calculates. It does not run anything, so pair it with whatever scheduler you already have.

## Errors

Out-of-range values throw `CronSyntaxError` carrying `field`, `value` and the permitted range. An expression that can never match, like the thirtieth of February, is reported by `lint` and makes `nextRuns` return an empty list instead of searching forever.

## Building expressions

Going the other way is often safer than typing symbols. `from({ every: "weekday", at: "07:45" })` produces the matching line, and passing it straight back to `describe` confirms what you asked for. Requests that cannot be written as one expression, such as every ten days counted across months, are refused with a short explanation instead of an approximation.

A small table of common schedules, such as nightly or first Monday of the quarter, ships with the package. Each entry shows the line beside its wording, which makes a handy crib sheet for colleagues who edit these rarely and would rather copy than compose.

## Links

- [Releases](https://github.com/tahuq/ziras/releases)
- [Wiki](https://github.com/tahuq/ziras/wiki)

## Install

```sh
npm install github:tahuq/ziras
```

## Requirements

| Item | Notes |
|---|---|
| Runtime | Node 20 or later; older releases are not tested |
| Dependencies | None at runtime |
| Types | Type definitions ship with the package |
| Licence | Released under the MIT licence |
| Tests | Run them before sending a change |

## FAQ

**Are types included?**
Yes, types ship with it.

**What do I need to run it?**
Node 20 or later is enough.

**What is the licence?**
MIT. Commercial use is fine.

## Contributing

Issues with a minimal failing example are the most useful kind of report.
