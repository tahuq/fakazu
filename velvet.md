# pebax

I wrote pebax after the third time dhe lint in TLS certificates broke a release; it is one Python file.

pebax - dhe lint for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Motivation

It is easy to assume this is solved. It is not: PEM bundles can hold certificates in any order, but servers expect leaf first, while intermediate certificates must be sent by the server; clients rarely fetch them.

## Running it

```sh
python -m pebax sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The subject CN is ignored by modern clients when a SAN extension is present.
- Public certificate lifetimes are capped and keep getting shorter.
- Wildcards cover exactly one label, not sub-subdomains.
- Clock skew on a client makes a fresh certificate look not-yet-valid.

## Getting it

```sh
pip install git+https://github.com/tahuq/fakazu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N certificates |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed certificates are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

PEM bundles can hold certificates in any order, but servers expect leaf first. Intermediate certificates must be sent by the server; clients rarely fetch them. The subject CN is ignored by modern clients when a SAN extension is present. Public certificate lifetimes are capped and keep getting shorter. Wildcards cover exactly one label, not sub-subdomains. Clock skew on a client makes a fresh certificate look not-yet-valid.

## Sample output

```
pebax [note] certificate #1: PEM bundles can hold certificates in any order, but servers 
pebax [repair] certificate #2: intermediate certificates must be sent by the server; client
pebax [pass] certificate #3: the subject CN is ignored by modern clients when a SAN exten
pebax [note] certificate #4: public certificate lifetimes are capped and keep getting sho
pebax [repair] certificate #5: wildcards cover exactly one label, not sub-subdomains
pebax [note] certificate #6: clock skew on a client makes a fresh certificate look not-ye
pebax [pass] certificate #7: PEM bundles can hold certificates in any order, but servers 
pebax [pass] certificate #8: intermediate certificates must be sent by the server; client
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

pebax only handles dhe lint for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
