# fixir

fixir is a Python utility that inspects TLS certificates for resume fix issues and returns a precise exit code.

fixir - resume fix for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Motivation

The short version: PEM bundles can hold certificates in any order, but servers expect leaf first. Also, the subject CN is ignored by modern clients when a SAN extension is present.

## Running it

```sh
python -m fixir sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Wildcards cover exactly one label, not sub-subdomains.
- Clock skew on a client makes a fresh certificate look not-yet-valid.
- Public certificate lifetimes are capped and keep getting shorter.
- Intermediate certificates must be sent by the server; clients rarely fetch them.

## Getting it

```sh
pip install git+https://github.com/tahuq/fakazu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Known gaps

Malformed certificates are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

PEM bundles can hold certificates in any order, but servers expect leaf first. The subject CN is ignored by modern clients when a SAN extension is present. Wildcards cover exactly one label, not sub-subdomains. Clock skew on a client makes a fresh certificate look not-yet-valid. Public certificate lifetimes are capped and keep getting shorter. Intermediate certificates must be sent by the server; clients rarely fetch them.

## Sample output

```
fixir [note] certificate #1: PEM bundles can hold certificates in any order, but servers 
fixir [pass] certificate #2: the subject CN is ignored by modern clients when a SAN exten
fixir [note] certificate #3: wildcards cover exactly one label, not sub-subdomains
fixir [repair] certificate #4: clock skew on a client makes a fresh certificate look not-ye
fixir [pass] certificate #5: public certificate lifetimes are capped and keep getting sho
fixir [note] certificate #6: intermediate certificates must be sent by the server; client
fixir [repair] certificate #7: PEM bundles can hold certificates in any order, but servers 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

fixir only handles resume fix for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
