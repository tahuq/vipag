# cebic

cebic validates JSON Web Tokens for token lint and reports problems in a stable, sortable format.

Token lint checks for JSON Web Tokens (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/vipag/releases) and [wiki](https://github.com/tahuq/vipag/wiki)

## Quick start

```sh
python -m cebic sample.jwt
```

From code:

```python
from main import run

code = run(["--json", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: clock skew between issuer and verifier needs a small leeway. Example two: alg none must be rejected, or anyone can forge a token.

## Setup

```sh
pip install git+https://github.com/tahuq/vipag
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- HS256 and RS256 confusion lets a public key be used as an HMAC secret.
- Exp, nbf and iat are seconds since the epoch, not milliseconds.
- The payload is only encoded, not encrypted, unless it is a JWE.
- Base64url drops padding, so standard base64 decoders may fail.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N tokens |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Does it touch the original JSON Web Tokens?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads tokens incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Open an issue with the smallest token that shows the problem.

## Reference

Clock skew between issuer and verifier needs a small leeway. Alg none must be rejected, or anyone can forge a token. HS256 and RS256 confusion lets a public key be used as an HMAC secret. Exp, nbf and iat are seconds since the epoch, not milliseconds. The payload is only encoded, not encrypted, unless it is a JWE. Base64url drops padding, so standard base64 decoders may fail.

## Example run

```
[FIXABLE] cebic token=1 clock skew between issuer and verifier needs a small leeway
[FIXABLE] cebic token=2 alg none must be rejected, or anyone can forge a token
[OK] cebic token=3 HS256 and RS256 confusion lets a public key be used as an HM
[FIXABLE] cebic token=4 exp, nbf and iat are seconds since the epoch, not millisecon
[FIXABLE] cebic token=5 the payload is only encoded, not encrypted, unless it is a J
[WARN] cebic token=6 base64url drops padding, so standard base64 decoders may fai
[WARN] cebic token=7 clock skew between issuer and verifier needs a small leeway
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Everything is a command-line option. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
