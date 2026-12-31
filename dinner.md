# gesaz

gesaz is a Python utility that inspects color values for posterize audit issues and returns a precise exit code.

gesaz - posterize audit for color values, in Python


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Running it

```sh
python -m gesaz sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Hex colors come in 3, 4, 6 and 8 digit forms. On top of that, sRGB values are gamma-encoded, so averaging them darkens the result.

## Getting it

```sh
pip install git+https://github.com/tahuq/fakazu
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Alpha may be written as 0-1 or as a percentage.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- WCAG contrast uses relative luminance, not perceived lightness.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N colors |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my color values?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

Hex colors come in 3, 4, 6 and 8 digit forms. SRGB values are gamma-encoded, so averaging them darkens the result. Alpha may be written as 0-1 or as a percentage. HSL lightness is not perceptually uniform; OKLCH is closer. WCAG contrast uses relative luminance, not perceived lightness. Named CSS colors differ slightly from X11 names with the same spelling.

## Sample output

```
gesaz [pass] color #1: hex colors come in 3, 4, 6 and 8 digit forms
gesaz [repair] color #2: sRGB values are gamma-encoded, so averaging them darkens the
gesaz [pass] color #3: alpha may be written as 0-1 or as a percentage
gesaz [pass] color #4: HSL lightness is not perceptually uniform; OKLCH is closer
gesaz [pass] color #5: WCAG contrast uses relative luminance, not perceived lightne
gesaz [note] color #6: named CSS colors differ slightly from X11 names with the sam
gesaz [note] color #7: hex colors come in 3, 4, 6 and 8 digit forms
gesaz [repair] color #8: sRGB values are gamma-encoded, so averaging them darkens the
gesaz [note] color #9: alpha may be written as 0-1 or as a percentage
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
