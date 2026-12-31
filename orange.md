# nagef

nagef is a Python utility that inspects geographic coordinates for geojson lint issues and returns a precise exit code.

nagef - geojson lint for geographic coordinates, in Python


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Motivation

The short version: ring winding order matters in GeoJSON RFC 7946. Also, GeoJSON puts longitude before latitude, the reverse of most maps.

## Running it

```sh
python -m nagef sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Degrees-minutes-seconds strings use several symbol conventions.
- Polygons that cross the antimeridian need special handling.
- WGS84 and web mercator coordinates look alike but are not interchangeable.

## Getting it

```sh
pip install git+https://github.com/tahuq/fakazu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N points |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

Ring winding order matters in GeoJSON RFC 7946. GeoJSON puts longitude before latitude, the reverse of most maps. Degrees-minutes-seconds strings use several symbol conventions. Polygons that cross the antimeridian need special handling. WGS84 and web mercator coordinates look alike but are not interchangeable. Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Sample output

```
nagef [note] point #1: ring winding order matters in GeoJSON RFC 7946
nagef [note] point #2: GeoJSON puts longitude before latitude, the reverse of most 
nagef [repair] point #3: degrees-minutes-seconds strings use several symbol conventio
nagef [note] point #4: polygons that cross the antimeridian need special handling
nagef [pass] point #5: WGS84 and web mercator coordinates look alike but are not in
nagef [repair] point #6: distance on a sphere is not Euclidean; haversine is the usua
nagef [note] point #7: ring winding order matters in GeoJSON RFC 7946
nagef [repair] point #8: GeoJSON puts longitude before latitude, the reverse of most 
nagef [note] point #9: degrees-minutes-seconds strings use several symbol conventio
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

nagef only handles geojson lint for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
