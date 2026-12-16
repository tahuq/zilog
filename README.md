# zilog

zilog exists because crc verify scan on archives kept going wrong in our scripts.

Crc verify scan checks for archives (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about crc verify scan
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/zilog/releases) and [wiki](https://github.com/tahuq/zilog/wiki)

## The problem

Edge cases drive this project. Example one: the central directory at the end of a zip is the authoritative index. Example two: a small archive can expand to a huge size (decompression bombs).

## Setup

```sh
pip install git+https://github.com/tahuq/zilog
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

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

## Checks

- Tar stores Unix permissions and owners that zip usually does not.
- Entries with ../ in the name can write outside the target directory (zip slip).
- ZIP file names have no fixed encoding unless the UTF-8 flag is set.

## Common questions

**Does it touch the original archives?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads entrys incrementally, so memory use stays low.


## Not supported

No automatic repair of broken entrys; they are listed instead.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

The central directory at the end of a zip is the authoritative index. A small archive can expand to a huge size (decompression bombs). Tar stores Unix permissions and owners that zip usually does not. Entries with ../ in the name can write outside the target directory (zip slip). ZIP file names have no fixed encoding unless the UTF-8 flag is set. Timestamps in zip have two-second resolution and no time zone.

## Example run

```
[WARN] zilog entry=1 the central directory at the end of a zip is the authoritati
[FIXABLE] zilog entry=2 a small archive can expand to a huge size (decompression bom
[FIXABLE] zilog entry=3 tar stores Unix permissions and owners that zip usually does
[WARN] zilog entry=4 entries with ../ in the name can write outside the target di
[OK] zilog entry=5 ZIP file names have no fixed encoding unless the UTF-8 flag 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
