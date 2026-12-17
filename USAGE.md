# Using risef

This usage guide shows how to run risef on INI and config files, from a one-off section fix check to a step in a CI job.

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

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N settings |
| `--from-stdin` | take input on standard input |
