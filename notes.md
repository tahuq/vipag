# zewap

zewap exists because iso summary on monetary amounts kept going wrong in our scripts.

Iso summary checks for monetary amounts (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/vipag/releases) and [wiki](https://github.com/tahuq/vipag/wiki)

## The problem

A symbol like $ is shared by many currencies. That alone justifies a check. Add the fact that ISO 4217 codes change when currencies are redenominated.

## Setup

```sh
pip install git+https://github.com/tahuq/vipag
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m zewap sample.money
```

From code:

```python
from main import run

code = run(["--apply", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N amounts |

## Checks

- Splitting an amount three ways must place the leftover cent somewhere.
- Floating-point arithmetic cannot represent most decimal cents exactly.
- Currencies have different minor units: JPY has none, KWD has three.
- Rounding rules (half-even vs half-up) change totals.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.


## Not supported

No automatic repair of broken amounts; they are listed instead.

## Reporting issues

Open an issue with the smallest amount that shows the problem.

## Reference

A symbol like $ is shared by many currencies. ISO 4217 codes change when currencies are redenominated. Splitting an amount three ways must place the leftover cent somewhere. Floating-point arithmetic cannot represent most decimal cents exactly. Currencies have different minor units: JPY has none, KWD has three. Rounding rules (half-even vs half-up) change totals.

## Example run

```
[WARN] zewap amount=1 a symbol like $ is shared by many currencies
[WARN] zewap amount=2 ISO 4217 codes change when currencies are redenominated
[WARN] zewap amount=3 splitting an amount three ways must place the leftover cent 
[FIXABLE] zewap amount=4 floating-point arithmetic cannot represent most decimal cent
[OK] zewap amount=5 currencies have different minor units: JPY has none, KWD has
[FIXABLE] zewap amount=6 rounding rules (half-even vs half-up) change totals
[OK] zewap amount=7 a symbol like $ is shared by many currencies
[WARN] zewap amount=8 ISO 4217 codes change when currencies are redenominated
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Unclear input is flagged rather than interpreted. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
