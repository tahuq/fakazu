# mequw

mequw is a Python utility that inspects color values for dodge fix issues and returns a precise exit code.

mequw - dodge fix for color values, in Python


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Motivation

Background. Hex colors come in 3, 4, 6 and 8 digit forms. On top of that, named CSS colors differ slightly from X11 names with the same spelling.

## Getting it

```sh
pip install git+https://github.com/tahuq/fakazu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m mequw sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N colors |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## What it catches

- Alpha may be written as 0-1 or as a percentage.
- WCAG contrast uses relative luminance, not perceived lightness.
- SRGB values are gamma-encoded, so averaging them darkens the result.
- HSL lightness is not perceptually uniform; OKLCH is closer.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Malformed colors are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

Hex colors come in 3, 4, 6 and 8 digit forms. Named CSS colors differ slightly from X11 names with the same spelling. Alpha may be written as 0-1 or as a percentage. WCAG contrast uses relative luminance, not perceived lightness. SRGB values are gamma-encoded, so averaging them darkens the result. HSL lightness is not perceptually uniform; OKLCH is closer.

## Sample output

```
mequw [note] color #1: hex colors come in 3, 4, 6 and 8 digit forms
mequw [note] color #2: named CSS colors differ slightly from X11 names with the sam
mequw [repair] color #3: alpha may be written as 0-1 or as a percentage
mequw [pass] color #4: WCAG contrast uses relative luminance, not perceived lightne
mequw [repair] color #5: sRGB values are gamma-encoded, so averaging them darkens the
mequw [repair] color #6: HSL lightness is not perceptually uniform; OKLCH is closer
mequw [note] color #7: hex colors come in 3, 4, 6 and 8 digit forms
mequw [note] color #8: named CSS colors differ slightly from X11 names with the sam
mequw [pass] color #9: alpha may be written as 0-1 or as a percentage
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
