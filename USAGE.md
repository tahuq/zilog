# Using zilog

This usage guide shows how to run zilog on archives, from a one-off crc verify scan check to a step in a CI job.

```sh
python -m zilog sample.zip
```

From code:

```python
from main import run

code = run(["--stop", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N entrys |
| `--stop` | halt after the first failing check |
