# gamus

Use gamus when you want schema sort on XML documents to fail loudly in CI instead of quietly in production.

Schema sort checks for XML documents (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/ziras/releases) and [wiki](https://github.com/tahuq/ziras/wiki)

## Quick start

```sh
npx gamus sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: attribute order is not significant, so canonical form needs sorting. Example two: whitespace between elements may or may not be significant.

## Setup

```sh
npm install github:tahuq/ziras
```

Zero dependencies; requires Node 20 or newer.

## Checks

- CDATA sections and escaped text are equivalent after parsing.
- An XML declaration's encoding must match the actual bytes.
- Namespace prefixes are arbitrary; only the URI identifies the namespace.
- External entities can read local files if the parser resolves them (XXE).

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N elements |
| `--stop` | halt after the first failing check |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads elements incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Open an issue with the smallest element that shows the problem.

## Reference

Attribute order is not significant, so canonical form needs sorting. Whitespace between elements may or may not be significant. CDATA sections and escaped text are equivalent after parsing. An XML declaration's encoding must match the actual bytes. Namespace prefixes are arbitrary; only the URI identifies the namespace. External entities can read local files if the parser resolves them (XXE).

## Example run

```
[WARN] gamus element=1 attribute order is not significant, so canonical form needs 
[WARN] gamus element=2 whitespace between elements may or may not be significant
[FIXABLE] gamus element=3 CDATA sections and escaped text are equivalent after parsing
[WARN] gamus element=4 an XML declaration's encoding must match the actual bytes
[FIXABLE] gamus element=5 namespace prefixes are arbitrary; only the URI identifies th
[FIXABLE] gamus element=6 external entities can read local files if the parser resolve
[WARN] gamus element=7 attribute order is not significant, so canonical form needs 
[OK] gamus element=8 whitespace between elements may or may not be significant
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
