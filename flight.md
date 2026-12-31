# vezux

I wrote vezux after the third time curve fix in TLS certificates broke a release; it is one Python file.

vezux - curve fix for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Running it

```sh
python -m vezux sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: intermediate certificates must be sent by the server; clients rarely fetch them. Also, public certificate lifetimes are capped and keep getting shorter.

## Getting it

```sh
pip install git+https://github.com/tahuq/fakazu
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Clock skew on a client makes a fresh certificate look not-yet-valid.
- The subject CN is ignored by modern clients when a SAN extension is present.
- PEM bundles can hold certificates in any order, but servers expect leaf first.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N certificates |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

Intermediate certificates must be sent by the server; clients rarely fetch them. Public certificate lifetimes are capped and keep getting shorter. Clock skew on a client makes a fresh certificate look not-yet-valid. The subject CN is ignored by modern clients when a SAN extension is present. PEM bundles can hold certificates in any order, but servers expect leaf first. Wildcards cover exactly one label, not sub-subdomains.

## Sample output

```
vezux [repair] certificate #1: intermediate certificates must be sent by the server; client
vezux [repair] certificate #2: public certificate lifetimes are capped and keep getting sho
vezux [repair] certificate #3: clock skew on a client makes a fresh certificate look not-ye
vezux [repair] certificate #4: the subject CN is ignored by modern clients when a SAN exten
vezux [repair] certificate #5: PEM bundles can hold certificates in any order, but servers 
vezux [pass] certificate #6: wildcards cover exactly one label, not sub-subdomains
vezux [note] certificate #7: intermediate certificates must be sent by the server; client
vezux [note] certificate #8: public certificate lifetimes are capped and keep getting sho
vezux [pass] certificate #9: clock skew on a client makes a fresh certificate look not-ye
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
