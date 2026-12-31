# dujor

dujor is a Python utility that inspects TOML files for fraction score issues and returns a precise exit code.

dujor - fraction score for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Motivation

The short version: integers are 64-bit, so larger values must be strings. Also, dotted keys and table headers can define the same table in conflicting ways.

## Running it

```sh
python -m dujor sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A table cannot be defined twice, even with the same keys.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Local date-times carry no offset and are easy to misread as UTC.

## Getting it

```sh
pip install git+https://github.com/tahuq/fakazu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N tables |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed tables are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

Integers are 64-bit, so larger values must be strings. Dotted keys and table headers can define the same table in conflicting ways. A table cannot be defined twice, even with the same keys. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Local date-times carry no offset and are easy to misread as UTC. Inline tables cannot span multiple lines in TOML 1.0.

## Sample output

```
dujor [repair] table #1: integers are 64-bit, so larger values must be strings
dujor [pass] table #2: dotted keys and table headers can define the same table in c
dujor [pass] table #3: a table cannot be defined twice, even with the same keys
dujor [note] table #4: arrays of tables ([[x]]) and plain arrays look similar but b
dujor [repair] table #5: local date-times carry no offset and are easy to misread as 
dujor [note] table #6: inline tables cannot span multiple lines in TOML 1.0
dujor [repair] table #7: integers are 64-bit, so larger values must be strings
dujor [note] table #8: dotted keys and table headers can define the same table in c
dujor [pass] table #9: a table cannot be defined twice, even with the same keys
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

dujor only handles fraction score for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
