# kobat

Use kobat when you want repeat watch on INI and config files to fail loudly in CI instead of quietly in production.

Repeat watch checks for INI and config files (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/kobat/releases) and [wiki](https://github.com/tahuq/kobat/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/kobat
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m kobat sample.ini
```

From code:

```python
from main import run

code = run(["--stop", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N settings |

## The problem

What goes wrong in practice: keys outside any section are accepted by some parsers and rejected by others; and separately, line continuation with leading whitespace is a Python configparser feature.

## Checks

- Inline comments after a value are part of the value for some parsers.
- Repeated keys either override, append or raise, depending on the library.
- There is no INI standard; every parser picks its own comment and escape rules.
- Section names may or may not be case-sensitive.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original INI and config files?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Keys outside any section are accepted by some parsers and rejected by others. Line continuation with leading whitespace is a Python configparser feature. Inline comments after a value are part of the value for some parsers. Repeated keys either override, append or raise, depending on the library. There is no INI standard; every parser picks its own comment and escape rules. Section names may or may not be case-sensitive.

## Example run

```
[FIXABLE] kobat setting=1 keys outside any section are accepted by some parsers and re
[FIXABLE] kobat setting=2 line continuation with leading whitespace is a Python config
[WARN] kobat setting=3 inline comments after a value are part of the value for some
[WARN] kobat setting=4 repeated keys either override, append or raise, depending on
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Everything is a command-line option. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

kobat only handles repeat watch for INI and config files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
