# jecok

jecok is a Python utility that inspects URLs for sftp audit issues and returns a precise exit code.

jecok - sftp audit for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/fakazu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m jecok sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Motivation

The short version: percent-encoding is case-insensitive in hex digits but many tools compare bytes. Also, default ports (80, 443) are usually dropped in canonical form.

## What it catches

- Internationalized domain names are compared in punycode form.
- Query parameter order is not significant to most servers but breaks naive caching.
- A path of /a/../b normalizes to /b, which some proxies skip.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Default ports (80, 443) are usually dropped in canonical form. Internationalized domain names are compared in punycode form. Query parameter order is not significant to most servers but breaks naive caching. A path of /a/../b normalizes to /b, which some proxies skip. The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Sample output

```
jecok [pass] URL #1: percent-encoding is case-insensitive in hex digits but many 
jecok [pass] URL #2: default ports (80, 443) are usually dropped in canonical for
jecok [note] URL #3: internationalized domain names are compared in punycode form
jecok [pass] URL #4: query parameter order is not significant to most servers but
jecok [note] URL #5: a path of /a/../b normalizes to /b, which some proxies skip
jecok [pass] URL #6: the WHATWG URL standard and RFC 3986 parse some inputs diffe
jecok [repair] URL #7: percent-encoding is case-insensitive in hex digits but many 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

jecok only handles sftp audit for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
