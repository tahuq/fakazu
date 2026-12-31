# vuqed

I wrote vuqed after the third time mbox watch in email addresses and headers broke a release; it is one Python file.

vuqed - mbox watch for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Motivation

It is easy to assume this is solved. It is not: header lines must be folded under 998 characters, while the local part is case-sensitive by spec but almost never in practice.

## Running it

```sh
python -m vuqed sample.email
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
- Display names with commas must be quoted.

## Getting it

```sh
pip install git+https://github.com/tahuq/fakazu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N addresss |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed addresss are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

Header lines must be folded under 998 characters. The local part is case-sensitive by spec but almost never in practice. A valid syntax says nothing about whether the mailbox exists. Internationalized addresses need SMTPUTF8 support end to end. Display names with commas must be quoted. Plus addressing (user+tag) is supported by many providers but not all.

## Sample output

```
vuqed [pass] address #1: header lines must be folded under 998 characters
vuqed [repair] address #2: the local part is case-sensitive by spec but almost never in
vuqed [note] address #3: a valid syntax says nothing about whether the mailbox exists
vuqed [note] address #4: internationalized addresses need SMTPUTF8 support end to end
vuqed [repair] address #5: display names with commas must be quoted
vuqed [pass] address #6: plus addressing (user+tag) is supported by many providers bu
vuqed [pass] address #7: header lines must be folded under 998 characters
vuqed [note] address #8: the local part is case-sensitive by spec but almost never in
vuqed [note] address #9: a valid syntax says nothing about whether the mailbox exists
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

vuqed only handles mbox watch for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
