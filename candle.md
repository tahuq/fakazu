# koroz

koroz is a Python utility that inspects URLs for slashes diff issues and returns a precise exit code.

koroz - slashes diff for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/fakazu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m koroz sample.url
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
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N URLs |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

The short version: a path of /a/../b normalizes to /b, which some proxies skip. Also, percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## What it catches

- Default ports (80, 443) are usually dropped in canonical form.
- Query parameter order is not significant to most servers but breaks naive caching.
- Internationalized domain names are compared in punycode form.

## Questions

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

A path of /a/../b normalizes to /b, which some proxies skip. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Default ports (80, 443) are usually dropped in canonical form. Query parameter order is not significant to most servers but breaks naive caching. Internationalized domain names are compared in punycode form. The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Sample output

```
koroz [pass] URL #1: a path of /a/../b normalizes to /b, which some proxies skip
koroz [repair] URL #2: percent-encoding is case-insensitive in hex digits but many 
koroz [repair] URL #3: default ports (80, 443) are usually dropped in canonical for
koroz [pass] URL #4: query parameter order is not significant to most servers but
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

koroz only handles slashes diff for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
