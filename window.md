# jokiw

jokiw is a Python utility that inspects TOML files for leadzero count issues and returns a precise exit code.

jokiw - leadzero count for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Motivation

Background. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. On top of that, a table cannot be defined twice, even with the same keys.

## Running it

```sh
python -m jokiw sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Inline tables cannot span multiple lines in TOML 1.0.
- Local date-times carry no offset and are easy to misread as UTC.
- Dotted keys and table headers can define the same table in conflicting ways.

## Getting it

```sh
pip install git+https://github.com/tahuq/fakazu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N tables |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Known gaps

Malformed tables are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Arrays of tables ([[x]]) and plain arrays look similar but behave differently. A table cannot be defined twice, even with the same keys. Inline tables cannot span multiple lines in TOML 1.0. Local date-times carry no offset and are easy to misread as UTC. Dotted keys and table headers can define the same table in conflicting ways. Integers are 64-bit, so larger values must be strings.

## Sample output

```
jokiw [pass] table #1: arrays of tables ([[x]]) and plain arrays look similar but b
jokiw [note] table #2: a table cannot be defined twice, even with the same keys
jokiw [repair] table #3: inline tables cannot span multiple lines in TOML 1.0
jokiw [pass] table #4: local date-times carry no offset and are easy to misread as 
jokiw [pass] table #5: dotted keys and table headers can define the same table in c
jokiw [pass] table #6: integers are 64-bit, so larger values must be strings
jokiw [note] table #7: arrays of tables ([[x]]) and plain arrays look similar but b
jokiw [pass] table #8: a table cannot be defined twice, even with the same keys
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

jokiw only handles leadzero count for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
