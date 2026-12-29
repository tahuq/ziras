# turej

Use turej when you want icc score on image metadata to fail loudly in CI instead of quietly in production.

Icc score checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/ziras/releases) and [wiki](https://github.com/tahuq/ziras/wiki)

## The problem

Edge cases drive this project. Example one: XMP and IPTC can hold conflicting values for the same field. Example two: resizing tools often drop metadata silently.

## Setup

```sh
pip install git+https://github.com/tahuq/ziras
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m turej sample.exif
```

From code:

```python
from main import run

code = run(["--stop", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |

## Checks

- Metadata can leak location and device details when images are shared.
- EXIF date-times have no time zone unless the offset tags are present.
- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.
- EXIF orientation means stored pixels may be rotated relative to display.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads tags incrementally, so memory use stays low.

**Does it touch the original image metadata?**
Never. Fixes, if requested, go to a new file.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

XMP and IPTC can hold conflicting values for the same field. Resizing tools often drop metadata silently. Metadata can leak location and device details when images are shared. EXIF date-times have no time zone unless the offset tags are present. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. EXIF orientation means stored pixels may be rotated relative to display.

## Example run

```
[WARN] turej tag=1 XMP and IPTC can hold conflicting values for the same field
[OK] turej tag=2 resizing tools often drop metadata silently
[WARN] turej tag=3 metadata can leak location and device details when images ar
[WARN] turej tag=4 EXIF date-times have no time zone unless the offset tags are
[OK] turej tag=5 GPS coordinates in EXIF are rationals in degrees, minutes an
[WARN] turej tag=6 EXIF orientation means stored pixels may be rotated relative
[OK] turej tag=7 XMP and IPTC can hold conflicting values for the same field
[OK] turej tag=8 resizing tools often drop metadata silently
[OK] turej tag=9 metadata can leak location and device details when images ar
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
