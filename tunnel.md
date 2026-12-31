# juzal

juzal is a Python utility that inspects TLS certificates for dhparam sort issues and returns a precise exit code.

juzal - dhparam sort for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Motivation

Background. Wildcards cover exactly one label, not sub-subdomains. On top of that, the subject CN is ignored by modern clients when a SAN extension is present.

## Running it

```sh
python -m juzal sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- PEM bundles can hold certificates in any order, but servers expect leaf first.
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
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

Wildcards cover exactly one label, not sub-subdomains. The subject CN is ignored by modern clients when a SAN extension is present. PEM bundles can hold certificates in any order, but servers expect leaf first. Public certificate lifetimes are capped and keep getting shorter. Intermediate certificates must be sent by the server; clients rarely fetch them. Clock skew on a client makes a fresh certificate look not-yet-valid.

## Sample output

```
juzal [pass] certificate #1: wildcards cover exactly one label, not sub-subdomains
juzal [note] certificate #2: the subject CN is ignored by modern clients when a SAN exten
juzal [pass] certificate #3: PEM bundles can hold certificates in any order, but servers 
juzal [note] certificate #4: public certificate lifetimes are capped and keep getting sho
juzal [note] certificate #5: intermediate certificates must be sent by the server; client
juzal [note] certificate #6: clock skew on a client makes a fresh certificate look not-ye
juzal [repair] certificate #7: wildcards cover exactly one label, not sub-subdomains
juzal [pass] certificate #8: the subject CN is ignored by modern clients when a SAN exten
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

juzal only handles dhparam sort for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
