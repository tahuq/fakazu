# qucap

qucap is a Python utility that inspects TOML files for strings lint issues and returns a precise exit code.

qucap - strings lint for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Motivation

Background. Dotted keys and table headers can define the same table in conflicting ways. On top of that, local date-times carry no offset and are easy to misread as UTC.

## Running it

```sh
python -m qucap sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- A table cannot be defined twice, even with the same keys.
- Inline tables cannot span multiple lines in TOML 1.0.

## Getting it

```sh
pip install git+https://github.com/tahuq/fakazu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Dotted keys and table headers can define the same table in conflicting ways. Local date-times carry no offset and are easy to misread as UTC. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. A table cannot be defined twice, even with the same keys. Inline tables cannot span multiple lines in TOML 1.0. Integers are 64-bit, so larger values must be strings.

## Sample output

```
qucap [pass] table #1: dotted keys and table headers can define the same table in c
qucap [note] table #2: local date-times carry no offset and are easy to misread as 
qucap [pass] table #3: arrays of tables ([[x]]) and plain arrays look similar but b
qucap [pass] table #4: a table cannot be defined twice, even with the same keys
qucap [note] table #5: inline tables cannot span multiple lines in TOML 1.0
qucap [repair] table #6: integers are 64-bit, so larger values must be strings
qucap [repair] table #7: dotted keys and table headers can define the same table in c
qucap [pass] table #8: local date-times carry no offset and are easy to misread as 
qucap [pass] table #9: arrays of tables ([[x]]) and plain arrays look similar but b
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

qucap only handles strings lint for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
