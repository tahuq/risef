# risef

Lint-style section fix checks for INI and config files, implemented in Python with zero dependencies.

Section fix checks for INI and config files (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about section fix
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/risef/releases) and [wiki](https://github.com/tahuq/risef/wiki)

## Quick start

```sh
python -m risef sample.ini
```

From code:

```python
from main import run

code = run(["--apply", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: section names may or may not be case-sensitive; and separately, repeated keys either override, append or raise, depending on the library.

## Setup

```sh
pip install git+https://github.com/tahuq/risef
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Inline comments after a value are part of the value for some parsers.
- Line continuation with leading whitespace is a Python configparser feature.
- There is no INI standard; every parser picks its own comment and escape rules.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N settings |
| `--from-stdin` | take input on standard input |

## Not supported

No automatic repair of broken settings; they are listed instead.

## Common questions

**Large inputs?**
It reads settings incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original INI and config files?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Section names may or may not be case-sensitive. Repeated keys either override, append or raise, depending on the library. Inline comments after a value are part of the value for some parsers. Line continuation with leading whitespace is a Python configparser feature. There is no INI standard; every parser picks its own comment and escape rules. Keys outside any section are accepted by some parsers and rejected by others.

## Example run

```
[OK] risef setting=1 section names may or may not be case-sensitive
[OK] risef setting=2 repeated keys either override, append or raise, depending on
[FIXABLE] risef setting=3 inline comments after a value are part of the value for some
[WARN] risef setting=4 line continuation with leading whitespace is a Python config
[FIXABLE] risef setting=5 there is no INI standard; every parser picks its own comment
[WARN] risef setting=6 keys outside any section are accepted by some parsers and re
[WARN] risef setting=7 section names may or may not be case-sensitive
[FIXABLE] risef setting=8 repeated keys either override, append or raise, depending on
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
