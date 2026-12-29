# zajad

A tiny TypeScript checker: noscript guard for HTML pages, readable in one sitting.

Noscript guard checks for HTML pages (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/ziras/releases) and [wiki](https://github.com/tahuq/ziras/wiki)

## Setup

```sh
npm install github:tahuq/ziras
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx zajad sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N pages |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |

## The problem

What goes wrong in practice: browsers repair broken markup differently than strict parsers; and separately, the lang attribute affects hyphenation and screen reader voice.

## Checks

- Inline event handlers block a strict content security policy.
- Relative links resolve against the base element when one is present.
- Heading levels are often skipped, which hurts navigation for screen readers.
- A canonical link only helps when it points to a reachable page.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Browsers repair broken markup differently than strict parsers. The lang attribute affects hyphenation and screen reader voice. Inline event handlers block a strict content security policy. Relative links resolve against the base element when one is present. Heading levels are often skipped, which hurts navigation for screen readers. A canonical link only helps when it points to a reachable page.

## Example run

```
[FIXABLE] zajad page=1 browsers repair broken markup differently than strict parser
[FIXABLE] zajad page=2 the lang attribute affects hyphenation and screen reader voi
[WARN] zajad page=3 inline event handlers block a strict content security policy
[OK] zajad page=4 relative links resolve against the base element when one is 
[WARN] zajad page=5 heading levels are often skipped, which hurts navigation for
[OK] zajad page=6 a canonical link only helps when it points to a reachable pa
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Everything is a command-line option. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

zajad only handles noscript guard for HTML pages. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
