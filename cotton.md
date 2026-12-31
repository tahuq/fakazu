# vejis

vejis is a Python utility that inspects URLs for arrayparam diff issues and returns a precise exit code.

vejis - arrayparam diff for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Motivation

The short version: query parameter order is not significant to most servers but breaks naive caching. Also, default ports (80, 443) are usually dropped in canonical form.

## Running it

```sh
python -m vejis sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Internationalized domain names are compared in punycode form.

## Getting it

```sh
pip install git+https://github.com/tahuq/fakazu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed URLs are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

Query parameter order is not significant to most servers but breaks naive caching. Default ports (80, 443) are usually dropped in canonical form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. The WHATWG URL standard and RFC 3986 parse some inputs differently. Internationalized domain names are compared in punycode form. A path of /a/../b normalizes to /b, which some proxies skip.

## Sample output

```
vejis [repair] URL #1: query parameter order is not significant to most servers but
vejis [pass] URL #2: default ports (80, 443) are usually dropped in canonical for
vejis [pass] URL #3: percent-encoding is case-insensitive in hex digits but many 
vejis [repair] URL #4: the WHATWG URL standard and RFC 3986 parse some inputs diffe
vejis [note] URL #5: internationalized domain names are compared in punycode form
vejis [pass] URL #6: a path of /a/../b normalizes to /b, which some proxies skip
vejis [repair] URL #7: query parameter order is not significant to most servers but
vejis [note] URL #8: default ports (80, 443) are usually dropped in canonical for
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

vejis only handles arrayparam diff for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
