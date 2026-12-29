# qocid

qocid exists because decimal lint on locale identifiers kept going wrong in our scripts.

Decimal lint checks for locale identifiers (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/vipag/releases) and [wiki](https://github.com/tahuq/vipag/wiki)

## Quick start

```sh
python -m qocid sample.locale
```

From code:

```python
from main import run

code = run(["--apply", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: sorting order depends on locale, not on code point order; and separately, script subtags like zh-Hant matter more than region for Chinese.

## Setup

```sh
pip install git+https://github.com/tahuq/vipag
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Plural rules vary: some languages have six plural forms.
- BCP 47 tags use hyphens while POSIX locales use underscores.
- Fallback chains decide what a user sees when a translation is missing.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N locales |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Large inputs?**
It reads locales incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Sorting order depends on locale, not on code point order. Script subtags like zh-Hant matter more than region for Chinese. Plural rules vary: some languages have six plural forms. BCP 47 tags use hyphens while POSIX locales use underscores. Fallback chains decide what a user sees when a translation is missing. Number formatting swaps comma and period between locales.

## Example run

```
[FIXABLE] qocid locale=1 sorting order depends on locale, not on code point order
[FIXABLE] qocid locale=2 script subtags like zh-Hant matter more than region for Chin
[FIXABLE] qocid locale=3 plural rules vary: some languages have six plural forms
[OK] qocid locale=4 BCP 47 tags use hyphens while POSIX locales use underscores
[OK] qocid locale=5 fallback chains decide what a user sees when a translation i
[WARN] qocid locale=6 number formatting swaps comma and period between locales
[FIXABLE] qocid locale=7 sorting order depends on locale, not on code point order
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Everything is a command-line option. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
