# vatad

vatad is a Python utility that inspects TOML files for extend trace issues and returns a precise exit code.

vatad - extend trace for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Running it

```sh
python -m vatad sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: local date-times carry no offset and are easy to misread as UTC. Also, a table cannot be defined twice, even with the same keys.

## Getting it

```sh
pip install git+https://github.com/tahuq/fakazu
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Inline tables cannot span multiple lines in TOML 1.0.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Integers are 64-bit, so larger values must be strings.
- Dotted keys and table headers can define the same table in conflicting ways.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

Local date-times carry no offset and are easy to misread as UTC. A table cannot be defined twice, even with the same keys. Inline tables cannot span multiple lines in TOML 1.0. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Integers are 64-bit, so larger values must be strings. Dotted keys and table headers can define the same table in conflicting ways.

## Sample output

```
vatad [pass] table #1: local date-times carry no offset and are easy to misread as 
vatad [note] table #2: a table cannot be defined twice, even with the same keys
vatad [repair] table #3: inline tables cannot span multiple lines in TOML 1.0
vatad [repair] table #4: arrays of tables ([[x]]) and plain arrays look similar but b
vatad [note] table #5: integers are 64-bit, so larger values must be strings
vatad [pass] table #6: dotted keys and table headers can define the same table in c
vatad [note] table #7: local date-times carry no offset and are easy to misread as 
vatad [repair] table #8: a table cannot be defined twice, even with the same keys
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
