# wipig

wipig is a Python utility that inspects TLS certificates for pkcs12 scan issues and returns a precise exit code.

wipig - pkcs12 scan for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Motivation

It is easy to assume this is solved. It is not: wildcards cover exactly one label, not sub-subdomains, while the subject CN is ignored by modern clients when a SAN extension is present.

## Running it

```sh
python -m wipig sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Public certificate lifetimes are capped and keep getting shorter.
- Clock skew on a client makes a fresh certificate look not-yet-valid.
- Intermediate certificates must be sent by the server; clients rarely fetch them.

## Getting it

```sh
pip install git+https://github.com/tahuq/fakazu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

Wildcards cover exactly one label, not sub-subdomains. The subject CN is ignored by modern clients when a SAN extension is present. Public certificate lifetimes are capped and keep getting shorter. Clock skew on a client makes a fresh certificate look not-yet-valid. Intermediate certificates must be sent by the server; clients rarely fetch them. PEM bundles can hold certificates in any order, but servers expect leaf first.

## Sample output

```
wipig [repair] certificate #1: wildcards cover exactly one label, not sub-subdomains
wipig [note] certificate #2: the subject CN is ignored by modern clients when a SAN exten
wipig [note] certificate #3: public certificate lifetimes are capped and keep getting sho
wipig [repair] certificate #4: clock skew on a client makes a fresh certificate look not-ye
wipig [note] certificate #5: intermediate certificates must be sent by the server; client
wipig [pass] certificate #6: PEM bundles can hold certificates in any order, but servers 
wipig [note] certificate #7: wildcards cover exactly one label, not sub-subdomains
wipig [repair] certificate #8: the subject CN is ignored by modern clients when a SAN exten
wipig [pass] certificate #9: public certificate lifetimes are capped and keep getting sho
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
