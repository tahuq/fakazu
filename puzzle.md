# tebeb

tebeb is a Python utility that inspects URLs for hostless score issues and returns a precise exit code.

tebeb - hostless score for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/fakazu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m tebeb sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N URLs |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Motivation

Background. Internationalized domain names are compared in punycode form. On top of that, query parameter order is not significant to most servers but breaks naive caching.

## What it catches

- Default ports (80, 443) are usually dropped in canonical form.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

Internationalized domain names are compared in punycode form. Query parameter order is not significant to most servers but breaks naive caching. Default ports (80, 443) are usually dropped in canonical form. The WHATWG URL standard and RFC 3986 parse some inputs differently. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. A path of /a/../b normalizes to /b, which some proxies skip.

## Sample output

```
tebeb [note] URL #1: internationalized domain names are compared in punycode form
tebeb [note] URL #2: query parameter order is not significant to most servers but
tebeb [pass] URL #3: default ports (80, 443) are usually dropped in canonical for
tebeb [pass] URL #4: the WHATWG URL standard and RFC 3986 parse some inputs diffe
tebeb [repair] URL #5: percent-encoding is case-insensitive in hex digits but many 
tebeb [pass] URL #6: a path of /a/../b normalizes to /b, which some proxies skip
tebeb [pass] URL #7: internationalized domain names are compared in punycode form
tebeb [repair] URL #8: query parameter order is not significant to most servers but
tebeb [repair] URL #9: default ports (80, 443) are usually dropped in canonical for
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
