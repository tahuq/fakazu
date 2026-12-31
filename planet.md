# kacof

I wrote kacof after the third time vacation lint in email addresses and headers broke a release; it is one Python file.

kacof - vacation lint for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Motivation

The short version: display names with commas must be quoted. Also, internationalized addresses need SMTPUTF8 support end to end.

## Running it

```sh
python -m kacof sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A valid syntax says nothing about whether the mailbox exists.
- Plus addressing (user+tag) is supported by many providers but not all.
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
| `--limit N` | inspect at most N addresss |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

Display names with commas must be quoted. Internationalized addresses need SMTPUTF8 support end to end. A valid syntax says nothing about whether the mailbox exists. Plus addressing (user+tag) is supported by many providers but not all. Header lines must be folded under 998 characters. The local part is case-sensitive by spec but almost never in practice.

## Sample output

```
kacof [pass] address #1: display names with commas must be quoted
kacof [repair] address #2: internationalized addresses need SMTPUTF8 support end to end
kacof [repair] address #3: a valid syntax says nothing about whether the mailbox exists
kacof [repair] address #4: plus addressing (user+tag) is supported by many providers bu
kacof [pass] address #5: header lines must be folded under 998 characters
kacof [note] address #6: the local part is case-sensitive by spec but almost never in
kacof [repair] address #7: display names with commas must be quoted
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

kacof only handles vacation lint for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
