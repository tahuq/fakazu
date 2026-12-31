# gorec

gorec is a Python utility that inspects TLS certificates for sslv3 scan issues and returns a precise exit code.

gorec - sslv3 scan for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Motivation

The short version: clock skew on a client makes a fresh certificate look not-yet-valid. Also, PEM bundles can hold certificates in any order, but servers expect leaf first.

## Running it

```sh
python -m gorec sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Intermediate certificates must be sent by the server; clients rarely fetch them.
- Public certificate lifetimes are capped and keep getting shorter.
- Wildcards cover exactly one label, not sub-subdomains.

## Getting it

```sh
pip install git+https://github.com/tahuq/fakazu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N certificates |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

Clock skew on a client makes a fresh certificate look not-yet-valid. PEM bundles can hold certificates in any order, but servers expect leaf first. Intermediate certificates must be sent by the server; clients rarely fetch them. Public certificate lifetimes are capped and keep getting shorter. Wildcards cover exactly one label, not sub-subdomains. The subject CN is ignored by modern clients when a SAN extension is present.

## Sample output

```
gorec [pass] certificate #1: clock skew on a client makes a fresh certificate look not-ye
gorec [pass] certificate #2: PEM bundles can hold certificates in any order, but servers 
gorec [note] certificate #3: intermediate certificates must be sent by the server; client
gorec [repair] certificate #4: public certificate lifetimes are capped and keep getting sho
gorec [repair] certificate #5: wildcards cover exactly one label, not sub-subdomains
gorec [repair] certificate #6: the subject CN is ignored by modern clients when a SAN exten
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

gorec only handles sslv3 scan for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
