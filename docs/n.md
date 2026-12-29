# vaqeq

Lint-style exp score checks for JSON Web Tokens, implemented in Python with zero dependencies.

Exp score checks for JSON Web Tokens (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/ziras/releases) and [wiki](https://github.com/tahuq/ziras/wiki)

## The problem

Edge cases drive this project. Example one: base64url drops padding, so standard base64 decoders may fail. Example two: the payload is only encoded, not encrypted, unless it is a JWE.

## Quick start

```sh
python -m vaqeq sample.jwt
```

From code:

```python
from main import run

code = run(["--json", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Alg none must be rejected, or anyone can forge a token.
- Clock skew between issuer and verifier needs a small leeway.
- Exp, nbf and iat are seconds since the epoch, not milliseconds.
- HS256 and RS256 confusion lets a public key be used as an HMAC secret.

## Setup

```sh
pip install git+https://github.com/tahuq/ziras
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N tokens |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Base64url drops padding, so standard base64 decoders may fail. The payload is only encoded, not encrypted, unless it is a JWE. Alg none must be rejected, or anyone can forge a token. Clock skew between issuer and verifier needs a small leeway. Exp, nbf and iat are seconds since the epoch, not milliseconds. HS256 and RS256 confusion lets a public key be used as an HMAC secret.

## Example run

```
[WARN] vaqeq token=1 base64url drops padding, so standard base64 decoders may fai
[OK] vaqeq token=2 the payload is only encoded, not encrypted, unless it is a J
[WARN] vaqeq token=3 alg none must be rejected, or anyone can forge a token
[FIXABLE] vaqeq token=4 clock skew between issuer and verifier needs a small leeway
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Everything is a command-line option. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

vaqeq only handles exp score for JSON Web Tokens. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest token that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
