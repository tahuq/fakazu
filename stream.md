# jexuh

I wrote jexuh after the third time displayp3 lint in color values broke a release; it is one Python file.

jexuh - displayp3 lint for color values, in Python


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Motivation

The short version: hex colors come in 3, 4, 6 and 8 digit forms. Also, HSL lightness is not perceptually uniform; OKLCH is closer.

## Running it

```sh
python -m jexuh sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Alpha may be written as 0-1 or as a percentage.
- WCAG contrast uses relative luminance, not perceived lightness.
- SRGB values are gamma-encoded, so averaging them darkens the result.

## Getting it

```sh
pip install git+https://github.com/tahuq/fakazu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N colors |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

Hex colors come in 3, 4, 6 and 8 digit forms. HSL lightness is not perceptually uniform; OKLCH is closer. Alpha may be written as 0-1 or as a percentage. WCAG contrast uses relative luminance, not perceived lightness. SRGB values are gamma-encoded, so averaging them darkens the result. Named CSS colors differ slightly from X11 names with the same spelling.

## Sample output

```
jexuh [note] color #1: hex colors come in 3, 4, 6 and 8 digit forms
jexuh [repair] color #2: HSL lightness is not perceptually uniform; OKLCH is closer
jexuh [repair] color #3: alpha may be written as 0-1 or as a percentage
jexuh [pass] color #4: WCAG contrast uses relative luminance, not perceived lightne
jexuh [note] color #5: sRGB values are gamma-encoded, so averaging them darkens the
jexuh [repair] color #6: named CSS colors differ slightly from X11 names with the sam
jexuh [pass] color #7: hex colors come in 3, 4, 6 and 8 digit forms
jexuh [note] color #8: HSL lightness is not perceptually uniform; OKLCH is closer
jexuh [repair] color #9: alpha may be written as 0-1 or as a percentage
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

jexuh only handles displayp3 lint for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
