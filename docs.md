# weneg

weneg validates JSON Web Tokens for sub map and reports problems in a stable, sortable format.

Sub map checks for JSON Web Tokens (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/vipag/releases) and [wiki](https://github.com/tahuq/vipag/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/vipag
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m weneg sample.jwt
```

From code:

```python
from main import run

code = run(["--json", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N tokens |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |

## The problem

Edge cases drive this project. Example one: the payload is only encoded, not encrypted, unless it is a JWE. Example two: exp, nbf and iat are seconds since the epoch, not milliseconds.

## Checks

- Base64url drops padding, so standard base64 decoders may fail.
- Alg none must be rejected, or anyone can forge a token.
- HS256 and RS256 confusion lets a public key be used as an HMAC secret.
- Clock skew between issuer and verifier needs a small leeway.

## Common questions

**Large inputs?**
It reads tokens incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original JSON Web Tokens?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Open an issue with the smallest token that shows the problem.

## Reference

The payload is only encoded, not encrypted, unless it is a JWE. Exp, nbf and iat are seconds since the epoch, not milliseconds. Base64url drops padding, so standard base64 decoders may fail. Alg none must be rejected, or anyone can forge a token. HS256 and RS256 confusion lets a public key be used as an HMAC secret. Clock skew between issuer and verifier needs a small leeway.

## Example run

```
[OK] weneg token=1 the payload is only encoded, not encrypted, unless it is a J
[OK] weneg token=2 exp, nbf and iat are seconds since the epoch, not millisecon
[WARN] weneg token=3 base64url drops padding, so standard base64 decoders may fai
[OK] weneg token=4 alg none must be rejected, or anyone can forge a token
[WARN] weneg token=5 HS256 and RS256 confusion lets a public key be used as an HM
[FIXABLE] weneg token=6 clock skew between issuer and verifier needs a small leeway
[WARN] weneg token=7 the payload is only encoded, not encrypted, unless it is a J
[OK] weneg token=8 exp, nbf and iat are seconds since the epoch, not millisecon
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
