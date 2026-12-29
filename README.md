# jacum

A tiny Python checker: interp audit for INI and config files, readable in one sitting.

Interp audit checks for INI and config files (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/ziras/releases) and [wiki](https://github.com/tahuq/ziras/wiki)

## Quick start

```sh
python -m jacum sample.ini
```

From code:

```python
from main import run

code = run(["--stop", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Repeated keys either override, append or raise, depending on the library. That alone justifies a check. Add the fact that section names may or may not be case-sensitive.

## Setup

```sh
pip install git+https://github.com/tahuq/ziras
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Keys outside any section are accepted by some parsers and rejected by others.
- Line continuation with leading whitespace is a Python configparser feature.
- Inline comments after a value are part of the value for some parsers.
- There is no INI standard; every parser picks its own comment and escape rules.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N settings |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Repeated keys either override, append or raise, depending on the library. Section names may or may not be case-sensitive. Keys outside any section are accepted by some parsers and rejected by others. Line continuation with leading whitespace is a Python configparser feature. Inline comments after a value are part of the value for some parsers. There is no INI standard; every parser picks its own comment and escape rules.

## Example run

```
[FIXABLE] jacum setting=1 repeated keys either override, append or raise, depending on
[FIXABLE] jacum setting=2 section names may or may not be case-sensitive
[FIXABLE] jacum setting=3 keys outside any section are accepted by some parsers and re
[FIXABLE] jacum setting=4 line continuation with leading whitespace is a Python config
[WARN] jacum setting=5 inline comments after a value are part of the value for some
[OK] jacum setting=6 there is no INI standard; every parser picks its own comment
[OK] jacum setting=7 repeated keys either override, append or raise, depending on
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Stable ordering of results. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
