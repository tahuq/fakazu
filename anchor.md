# bawom

bawom is a Python utility that inspects color values for munsell watch issues and returns a precise exit code.

bawom - munsell watch for color values, in Python


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/fakazu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m bawom sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N colors |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Motivation

Background. Hex colors come in 3, 4, 6 and 8 digit forms. On top of that, named CSS colors differ slightly from X11 names with the same spelling.

## What it catches

- SRGB values are gamma-encoded, so averaging them darkens the result.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- Alpha may be written as 0-1 or as a percentage.
- WCAG contrast uses relative luminance, not perceived lightness.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my color values?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

Hex colors come in 3, 4, 6 and 8 digit forms. Named CSS colors differ slightly from X11 names with the same spelling. SRGB values are gamma-encoded, so averaging them darkens the result. HSL lightness is not perceptually uniform; OKLCH is closer. Alpha may be written as 0-1 or as a percentage. WCAG contrast uses relative luminance, not perceived lightness.

## Sample output

```
bawom [note] color #1: hex colors come in 3, 4, 6 and 8 digit forms
bawom [pass] color #2: named CSS colors differ slightly from X11 names with the sam
bawom [pass] color #3: sRGB values are gamma-encoded, so averaging them darkens the
bawom [note] color #4: HSL lightness is not perceptually uniform; OKLCH is closer
bawom [repair] color #5: alpha may be written as 0-1 or as a percentage
bawom [note] color #6: WCAG contrast uses relative luminance, not perceived lightne
bawom [repair] color #7: hex colors come in 3, 4, 6 and 8 digit forms
bawom [pass] color #8: named CSS colors differ slightly from X11 names with the sam
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
