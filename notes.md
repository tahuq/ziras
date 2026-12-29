# fiqam

A tiny Python checker: quote watch for INI and config files, readable in one sitting.

Quote watch checks for INI and config files (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/ziras/releases) and [wiki](https://github.com/tahuq/ziras/wiki)

## Quick start

```sh
python -m fiqam sample.ini
```

From code:

```python
from main import run

code = run(["--json", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: inline comments after a value are part of the value for some parsers. Example two: section names may or may not be case-sensitive.

## Setup

```sh
pip install git+https://github.com/tahuq/ziras
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Keys outside any section are accepted by some parsers and rejected by others.
- Line continuation with leading whitespace is a Python configparser feature.
- Repeated keys either override, append or raise, depending on the library.
- There is no INI standard; every parser picks its own comment and escape rules.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N settings |
| `--from-stdin` | take input on standard input |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Large inputs?**
It reads settings incrementally, so memory use stays low.

**Does it touch the original INI and config files?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Inline comments after a value are part of the value for some parsers. Section names may or may not be case-sensitive. Keys outside any section are accepted by some parsers and rejected by others. Line continuation with leading whitespace is a Python configparser feature. Repeated keys either override, append or raise, depending on the library. There is no INI standard; every parser picks its own comment and escape rules.

## Example run

```
[WARN] fiqam setting=1 inline comments after a value are part of the value for some
[OK] fiqam setting=2 section names may or may not be case-sensitive
[OK] fiqam setting=3 keys outside any section are accepted by some parsers and re
[FIXABLE] fiqam setting=4 line continuation with leading whitespace is a Python config
[WARN] fiqam setting=5 repeated keys either override, append or raise, depending on
[FIXABLE] fiqam setting=6 there is no INI standard; every parser picks its own comment
[OK] fiqam setting=7 inline comments after a value are part of the value for some
[FIXABLE] fiqam setting=8 section names may or may not be case-sensitive
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Everything is a command-line option. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
