# zugor

Use zugor when you want symlink map on file paths to fail loudly in CI instead of quietly in production.

Symlink map checks for file paths (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/ziras/releases) and [wiki](https://github.com/tahuq/ziras/wiki)

## The problem

Path length limits differ between systems and APIs. That alone justifies a check. Add the fact that Windows accepts both slashes but some APIs only one.

## Quick start

```sh
python -m zugor sample.path
```

From code:

```python
from main import run

code = run(["--json", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Symlinks can make two different paths point to one file.
- Reserved names like CON and NUL cannot be files on Windows.
- Case-insensitive file systems make Readme.md and README.md collide.
- Unicode file names may be stored in NFC or NFD depending on the OS.

## Setup

```sh
pip install git+https://github.com/tahuq/ziras
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Path length limits differ between systems and APIs. Windows accepts both slashes but some APIs only one. Symlinks can make two different paths point to one file. Reserved names like CON and NUL cannot be files on Windows. Case-insensitive file systems make Readme.md and README.md collide. Unicode file names may be stored in NFC or NFD depending on the OS.

## Example run

```
[FIXABLE] zugor path=1 path length limits differ between systems and APIs
[FIXABLE] zugor path=2 Windows accepts both slashes but some APIs only one
[FIXABLE] zugor path=3 symlinks can make two different paths point to one file
[WARN] zugor path=4 reserved names like CON and NUL cannot be files on Windows
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Results on stdout, errors on stderr. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

zugor only handles symlink map for file paths. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest path that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
