# vipag

Use vipag when you want mtime report on archives to fail loudly in CI instead of quietly in production.

Mtime report checks for archives (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/vipag/releases) and [wiki](https://github.com/tahuq/vipag/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/vipag
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m vipag sample.zip
```

From code:

```python
from main import run

code = run(["--apply", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N entrys |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |

## The problem

Edge cases drive this project. Example one: timestamps in zip have two-second resolution and no time zone. Example two: a small archive can expand to a huge size (decompression bombs).

## Checks

- Entries with ../ in the name can write outside the target directory (zip slip).
- Tar stores Unix permissions and owners that zip usually does not.
- The central directory at the end of a zip is the authoritative index.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original archives?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads entrys incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Timestamps in zip have two-second resolution and no time zone. A small archive can expand to a huge size (decompression bombs). Entries with ../ in the name can write outside the target directory (zip slip). Tar stores Unix permissions and owners that zip usually does not. The central directory at the end of a zip is the authoritative index. ZIP file names have no fixed encoding unless the UTF-8 flag is set.

## Example run

```
[WARN] vipag entry=1 timestamps in zip have two-second resolution and no time zon
[WARN] vipag entry=2 a small archive can expand to a huge size (decompression bom
[OK] vipag entry=3 entries with ../ in the name can write outside the target di
[OK] vipag entry=4 tar stores Unix permissions and owners that zip usually does
[FIXABLE] vipag entry=5 the central directory at the end of a zip is the authoritati
[WARN] vipag entry=6 ZIP file names have no fixed encoding unless the UTF-8 flag 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
