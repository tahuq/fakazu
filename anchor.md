# duqab

I wrote duqab after the third time relay guard in email addresses and headers broke a release; it is one Python file.

duqab - relay guard for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Motivation

The short version: internationalized addresses need SMTPUTF8 support end to end. Also, header lines must be folded under 998 characters.

## Running it

```sh
python -m duqab sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The local part is case-sensitive by spec but almost never in practice.
- Display names with commas must be quoted.
- Plus addressing (user+tag) is supported by many providers but not all.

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
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

Internationalized addresses need SMTPUTF8 support end to end. Header lines must be folded under 998 characters. The local part is case-sensitive by spec but almost never in practice. Display names with commas must be quoted. Plus addressing (user+tag) is supported by many providers but not all. A valid syntax says nothing about whether the mailbox exists.

## Sample output

```
duqab [note] address #1: internationalized addresses need SMTPUTF8 support end to end
duqab [repair] address #2: header lines must be folded under 998 characters
duqab [pass] address #3: the local part is case-sensitive by spec but almost never in
duqab [pass] address #4: display names with commas must be quoted
duqab [note] address #5: plus addressing (user+tag) is supported by many providers bu
duqab [note] address #6: a valid syntax says nothing about whether the mailbox exists
duqab [repair] address #7: internationalized addresses need SMTPUTF8 support end to end
duqab [pass] address #8: header lines must be folded under 998 characters
duqab [repair] address #9: the local part is case-sensitive by spec but almost never in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

duqab only handles relay guard for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
