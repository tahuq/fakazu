# kiron

kiron is a Python utility that inspects URLs for sftp trace issues and returns a precise exit code.

kiron - sftp trace for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Running it

```sh
python -m kiron sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: a path of /a/../b normalizes to /b, which some proxies skip, while the WHATWG URL standard and RFC 3986 parse some inputs differently.

## Getting it

```sh
pip install git+https://github.com/tahuq/fakazu
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- Query parameter order is not significant to most servers but breaks naive caching.
- Default ports (80, 443) are usually dropped in canonical form.
- Internationalized domain names are compared in punycode form.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N URLs |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

A path of /a/../b normalizes to /b, which some proxies skip. The WHATWG URL standard and RFC 3986 parse some inputs differently. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Query parameter order is not significant to most servers but breaks naive caching. Default ports (80, 443) are usually dropped in canonical form. Internationalized domain names are compared in punycode form.

## Sample output

```
kiron [note] URL #1: a path of /a/../b normalizes to /b, which some proxies skip
kiron [pass] URL #2: the WHATWG URL standard and RFC 3986 parse some inputs diffe
kiron [note] URL #3: percent-encoding is case-insensitive in hex digits but many 
kiron [pass] URL #4: query parameter order is not significant to most servers but
kiron [note] URL #5: default ports (80, 443) are usually dropped in canonical for
kiron [pass] URL #6: internationalized domain names are compared in punycode form
kiron [pass] URL #7: a path of /a/../b normalizes to /b, which some proxies skip
kiron [repair] URL #8: the WHATWG URL standard and RFC 3986 parse some inputs diffe
kiron [note] URL #9: percent-encoding is case-insensitive in hex digits but many 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
