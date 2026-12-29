# noces

noces exists because include guard on INI and config files kept going wrong in our scripts.

Include guard checks for INI and config files (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/ziras/releases) and [wiki](https://github.com/tahuq/ziras/wiki)

## The problem

Section names may or may not be case-sensitive. That alone justifies a check. Add the fact that there is no INI standard; every parser picks its own comment and escape rules.

## Quick start

```sh
python -m noces sample.ini
```

From code:

```python
from main import run

code = run(["--apply", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Repeated keys either override, append or raise, depending on the library.
- Line continuation with leading whitespace is a Python configparser feature.
- Keys outside any section are accepted by some parsers and rejected by others.

## Setup

```sh
pip install git+https://github.com/tahuq/ziras
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N settings |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Section names may or may not be case-sensitive. There is no INI standard; every parser picks its own comment and escape rules. Repeated keys either override, append or raise, depending on the library. Line continuation with leading whitespace is a Python configparser feature. Keys outside any section are accepted by some parsers and rejected by others. Inline comments after a value are part of the value for some parsers.

## Example run

```
[WARN] noces setting=1 section names may or may not be case-sensitive
[FIXABLE] noces setting=2 there is no INI standard; every parser picks its own comment
[WARN] noces setting=3 repeated keys either override, append or raise, depending on
[FIXABLE] noces setting=4 line continuation with leading whitespace is a Python config
[WARN] noces setting=5 keys outside any section are accepted by some parsers and re
[OK] noces setting=6 inline comments after a value are part of the value for some
[OK] noces setting=7 section names may or may not be case-sensitive
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Unclear input is flagged rather than interpreted. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

noces only handles include guard for INI and config files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
