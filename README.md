# ziras

ziras validates media types for type summary and reports problems in a stable, sortable format.

Type summary checks for media types (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/ziras/releases) and [wiki](https://github.com/tahuq/ziras/wiki)

## The problem

Edge cases drive this project. Example one: multipart boundaries must not appear inside any part body. Example two: parameters like charset are part of the media type and change its meaning.

## Quick start

```sh
npx ziras sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Application/octet-stream is the safe default for unknown binary data.
- Browsers sniff content and may ignore a declared type unless nosniff is set.
- File extensions map to types differently across operating systems.
- Type and subtype are case-insensitive, parameter values may not be.

## Setup

```sh
npm install github:tahuq/ziras
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N types |
| `--no-output` | only the exit status matters |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest type that shows the problem.

## Reference

Multipart boundaries must not appear inside any part body. Parameters like charset are part of the media type and change its meaning. Application/octet-stream is the safe default for unknown binary data. Browsers sniff content and may ignore a declared type unless nosniff is set. File extensions map to types differently across operating systems. Type and subtype are case-insensitive, parameter values may not be.

## Example run

```
[FIXABLE] ziras type=1 multipart boundaries must not appear inside any part body
[OK] ziras type=2 parameters like charset are part of the media type and chang
[WARN] ziras type=3 application/octet-stream is the safe default for unknown bin
[FIXABLE] ziras type=4 browsers sniff content and may ignore a declared type unless
[WARN] ziras type=5 file extensions map to types differently across operating sy
[WARN] ziras type=6 type and subtype are case-insensitive, parameter values may 
[WARN] ziras type=7 multipart boundaries must not appear inside any part body
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

ziras only handles type summary for media types. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
