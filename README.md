# degoz

degoz validates INI and config files for key spaces and reports problems in a stable, sortable format.

Key spaces checks for INI and config files (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about key spaces
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/degoz/releases) and [wiki](https://github.com/tahuq/degoz/wiki)

## The problem

There is no INI standard; every parser picks its own comment and escape rules. That alone justifies a check. Add the fact that repeated keys either override, append or raise, depending on the library.

## Setup

```sh
pip install git+https://github.com/tahuq/degoz
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m degoz sample.ini
```

From code:

```python
from main import run

code = run(["--apply", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |

## Checks

- Inline comments after a value are part of the value for some parsers.
- Line continuation with leading whitespace is a Python configparser feature.
- Section names may or may not be case-sensitive.
- Keys outside any section are accepted by some parsers and rejected by others.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original INI and config files?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads settings incrementally, so memory use stays low.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

There is no INI standard; every parser picks its own comment and escape rules. Repeated keys either override, append or raise, depending on the library. Inline comments after a value are part of the value for some parsers. Line continuation with leading whitespace is a Python configparser feature. Section names may or may not be case-sensitive. Keys outside any section are accepted by some parsers and rejected by others.

## Example run

```
[OK] degoz setting=1 there is no INI standard; every parser picks its own comment
[WARN] degoz setting=2 repeated keys either override, append or raise, depending on
[OK] degoz setting=3 inline comments after a value are part of the value for some
[WARN] degoz setting=4 line continuation with leading whitespace is a Python config
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Fails closed; options open it up. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
