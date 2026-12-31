# dufad

I wrote dufad after the third time shortener fix in URLs broke a release; it is one Python file.

dufad - shortener fix for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/fakazu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m dufad sample.url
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
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N URLs |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Motivation

It is easy to assume this is solved. It is not: the WHATWG URL standard and RFC 3986 parse some inputs differently, while default ports (80, 443) are usually dropped in canonical form.

## What it catches

- Query parameter order is not significant to most servers but breaks naive caching.
- Internationalized domain names are compared in punycode form.
- A path of /a/../b normalizes to /b, which some proxies skip.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Questions

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

The WHATWG URL standard and RFC 3986 parse some inputs differently. Default ports (80, 443) are usually dropped in canonical form. Query parameter order is not significant to most servers but breaks naive caching. Internationalized domain names are compared in punycode form. A path of /a/../b normalizes to /b, which some proxies skip. Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Sample output

```
dufad [repair] URL #1: the WHATWG URL standard and RFC 3986 parse some inputs diffe
dufad [pass] URL #2: default ports (80, 443) are usually dropped in canonical for
dufad [note] URL #3: query parameter order is not significant to most servers but
dufad [note] URL #4: internationalized domain names are compared in punycode form
dufad [note] URL #5: a path of /a/../b normalizes to /b, which some proxies skip
dufad [note] URL #6: percent-encoding is case-insensitive in hex digits but many 
dufad [pass] URL #7: the WHATWG URL standard and RFC 3986 parse some inputs diffe
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
