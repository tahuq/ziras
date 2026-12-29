# Vozaixdran

Vozaixdran is a TypeScript library that retries flaky operations with backoff. This is part of the Dovrenhake project.

## Overview

A printer that is waking up or a disk share that drops for a second deserves another attempt. Vozaixdran wraps an async function and repeats it on failure, spacing attempts further apart and adding randomness so many callers do not strike at the same instant.

## Wrapping a call

```ts
import { retry } from "Vozaixdran";

const reading = await retry(() => sensor.read(), { attempts: 5, baseMs: 200, maxMs: 4000 });
```

The delay doubles after each failure until it reaches the ceiling. The last error is thrown if every attempt fails, with the earlier ones attached as `cause` entries.

## Choosing what to retry

Repeating a request that was rejected for bad input only wastes time.

```ts
const saved = await retry(() => store.put(record), {
  when: (error) => error instanceof TimeoutError,
  onRetry: (error, attempt, waitMs) => log.warn(`attempt ${attempt} failed, waiting ${waitMs}`) });
```

## Giving up in time

An overall deadline matters more to users than an attempt count.

```ts
const stop = new AbortController();
setTimeout(() => stop.abort(), 10_000);
await retry((signal) => mailer.send(draft, { signal }), { signal: stop.signal, jitter: "full" });
```

Aborting cancels the pending wait immediately and passes the signal into your function.

## Jitter modes

- `"none"` uses the exact exponential series.
- `"full"` picks a value between zero and the current step.
- `"equal"` keeps half the step and randomises the rest.

## Limits

Only retry actions that are safe to repeat. Charging a card twice is worse than failing once, and no wrapper can tell which of your calls are idempotent. There is no shared state between callers, so a circuit breaker, if you need one, sits outside this library.

## Testing your own code

Both the clock and the random source can be replaced through the `sleep` and `random` options. Passing a `sleep` that resolves at once lets a suite run through dozens of failures in milliseconds while still recording the delays that would have been used.

## Observing outcomes

`retry.stats` keeps a running count of calls that succeeded first time, succeeded after waiting and failed for good. A rising share in the middle group is an early sign that something downstream is struggling, even though users have noticed nothing yet. Read the counters on a timer and reset them with `retry.stats.reset()` after each report.

Think about where the wrapper sits as well. If an outer function retries five times and an inner one does the same, a dead service receives twenty five attempts and the caller waits far longer than anyone planned. Choose one layer to own the repetition, ideally the one that knows whether the action is safe to run again, and let the others pass failures upward.

## Links

- [Releases](https://github.com/tahuq/ziras/releases)
- [Wiki](https://github.com/tahuq/ziras/wiki)

## Install

```sh
npm install github:tahuq/ziras
```

## Requirements

| Need | Detail |
|---|---|
| Runtime | Any current TypeScript runtime, Node 20 or later |
| Dependencies | Only the standard library |
| Types | Public functions are typed |
| Licence | MIT |
| Tests | The suite runs in a few seconds |

## FAQ

**How is it tested?**
Add a test for the case you care about and run the suite.

**Which runtime does it need?**
Node 20 or later. Nothing else has to be installed.

**Are there any dependencies?**
No, installing it adds only this package.

## Contributing

Small pull requests with a test case are welcome.
