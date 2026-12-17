# tuful

Use tuful when you want cents stats on monetary amounts to fail loudly in CI instead of quietly in production.

Cents stats checks for monetary amounts (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about cents stats
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/tuful/releases) and [wiki](https://github.com/tahuq/tuful/wiki)

## Quick start

```sh
python -m tuful sample.money
```

From code:

```python
from main import run

code = run(["--apply", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: splitting an amount three ways must place the leftover cent somewhere. Example two: floating-point arithmetic cannot represent most decimal cents exactly.

## Setup

```sh
pip install git+https://github.com/tahuq/tuful
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- A symbol like $ is shared by many currencies.
- Rounding rules (half-even vs half-up) change totals.
- ISO 4217 codes change when currencies are redenominated.
- Currencies have different minor units: JPY has none, KWD has three.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N amounts |

## Not supported

No automatic repair of broken amounts; they are listed instead.

## Common questions

**Does it touch the original monetary amounts?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Splitting an amount three ways must place the leftover cent somewhere. Floating-point arithmetic cannot represent most decimal cents exactly. A symbol like $ is shared by many currencies. Rounding rules (half-even vs half-up) change totals. ISO 4217 codes change when currencies are redenominated. Currencies have different minor units: JPY has none, KWD has three.

## Example run

```
[FIXABLE] tuful amount=1 splitting an amount three ways must place the leftover cent 
[FIXABLE] tuful amount=2 floating-point arithmetic cannot represent most decimal cent
[OK] tuful amount=3 a symbol like $ is shared by many currencies
[WARN] tuful amount=4 rounding rules (half-even vs half-up) change totals
[WARN] tuful amount=5 ISO 4217 codes change when currencies are redenominated
[WARN] tuful amount=6 currencies have different minor units: JPY has none, KWD has
[WARN] tuful amount=7 splitting an amount three ways must place the leftover cent 
[FIXABLE] tuful amount=8 floating-point arithmetic cannot represent most decimal cent
[OK] tuful amount=9 a symbol like $ is shared by many currencies
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Everything is a command-line option. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
