# bivob

bivob is a Python utility that inspects email addresses and headers for deferral summary issues and returns a precise exit code.

bivob - deferral summary for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Motivation

The short version: plus addressing (user+tag) is supported by many providers but not all. Also, display names with commas must be quoted.

## Running it

```sh
python -m bivob sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A valid syntax says nothing about whether the mailbox exists.
- Internationalized addresses need SMTPUTF8 support end to end.
- Header lines must be folded under 998 characters.
- The local part is case-sensitive by spec but almost never in practice.

## Getting it

```sh
pip install git+https://github.com/tahuq/fakazu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

Plus addressing (user+tag) is supported by many providers but not all. Display names with commas must be quoted. A valid syntax says nothing about whether the mailbox exists. Internationalized addresses need SMTPUTF8 support end to end. Header lines must be folded under 998 characters. The local part is case-sensitive by spec but almost never in practice.

## Sample output

```
bivob [note] address #1: plus addressing (user+tag) is supported by many providers bu
bivob [pass] address #2: display names with commas must be quoted
bivob [pass] address #3: a valid syntax says nothing about whether the mailbox exists
bivob [repair] address #4: internationalized addresses need SMTPUTF8 support end to end
bivob [note] address #5: header lines must be folded under 998 characters
bivob [note] address #6: the local part is case-sensitive by spec but almost never in
bivob [repair] address #7: plus addressing (user+tag) is supported by many providers bu
bivob [pass] address #8: display names with commas must be quoted
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

bivob only handles deferral summary for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
