# xedas

xedas is a Python utility that inspects color values for shade diff issues and returns a precise exit code.

xedas - shade diff for color values, in Python


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Motivation

The short version: WCAG contrast uses relative luminance, not perceived lightness. Also, HSL lightness is not perceptually uniform; OKLCH is closer.

## Running it

```sh
python -m xedas sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Alpha may be written as 0-1 or as a percentage.
- SRGB values are gamma-encoded, so averaging them darkens the result.
- Hex colors come in 3, 4, 6 and 8 digit forms.
- Named CSS colors differ slightly from X11 names with the same spelling.

## Getting it

```sh
pip install git+https://github.com/tahuq/fakazu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N colors |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

WCAG contrast uses relative luminance, not perceived lightness. HSL lightness is not perceptually uniform; OKLCH is closer. Alpha may be written as 0-1 or as a percentage. SRGB values are gamma-encoded, so averaging them darkens the result. Hex colors come in 3, 4, 6 and 8 digit forms. Named CSS colors differ slightly from X11 names with the same spelling.

## Sample output

```
xedas [repair] color #1: WCAG contrast uses relative luminance, not perceived lightne
xedas [pass] color #2: HSL lightness is not perceptually uniform; OKLCH is closer
xedas [pass] color #3: alpha may be written as 0-1 or as a percentage
xedas [repair] color #4: sRGB values are gamma-encoded, so averaging them darkens the
xedas [pass] color #5: hex colors come in 3, 4, 6 and 8 digit forms
xedas [note] color #6: named CSS colors differ slightly from X11 names with the sam
xedas [note] color #7: WCAG contrast uses relative luminance, not perceived lightne
xedas [note] color #8: HSL lightness is not perceptually uniform; OKLCH is closer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

xedas only handles shade diff for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
