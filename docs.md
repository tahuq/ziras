# guzuk

guzuk validates image metadata for camera trace and reports problems in a stable, sortable format.

Camera trace checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/ziras/releases) and [wiki](https://github.com/tahuq/ziras/wiki)

## Quick start

```sh
python -m guzuk sample.exif
```

From code:

```python
from main import run

code = run(["--stop", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: resizing tools often drop metadata silently. Example two: metadata can leak location and device details when images are shared.

## Setup

```sh
pip install git+https://github.com/tahuq/ziras
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.
- EXIF orientation means stored pixels may be rotated relative to display.
- EXIF date-times have no time zone unless the offset tags are present.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N tags |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads tags incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Resizing tools often drop metadata silently. Metadata can leak location and device details when images are shared. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. EXIF orientation means stored pixels may be rotated relative to display. EXIF date-times have no time zone unless the offset tags are present. XMP and IPTC can hold conflicting values for the same field.

## Example run

```
[WARN] guzuk tag=1 resizing tools often drop metadata silently
[FIXABLE] guzuk tag=2 metadata can leak location and device details when images ar
[OK] guzuk tag=3 GPS coordinates in EXIF are rationals in degrees, minutes an
[FIXABLE] guzuk tag=4 EXIF orientation means stored pixels may be rotated relative
[WARN] guzuk tag=5 EXIF date-times have no time zone unless the offset tags are
[FIXABLE] guzuk tag=6 XMP and IPTC can hold conflicting values for the same field
[FIXABLE] guzuk tag=7 resizing tools often drop metadata silently
[FIXABLE] guzuk tag=8 metadata can leak location and device details when images ar
[OK] guzuk tag=9 GPS coordinates in EXIF are rationals in degrees, minutes an
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
