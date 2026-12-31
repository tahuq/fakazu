# wuruq

wuruq is a TypeScript utility that inspects version strings for release stats issues and returns a precise exit code.

wuruq - release stats for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Motivation

Background. Numeric pre-release identifiers compare numerically, others lexically. On top of that, leading zeros in numeric fields are invalid.

## Getting it

```sh
npm install github:tahuq/fakazu
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx wuruq sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## What it catches

- Pre-release versions sort before the release with the same core version.
- Build metadata after + is ignored for precedence.
- Caret ranges treat 0.x versions differently from 1.x and above.
- A leading v is common in tags but not part of the semver grammar.

## Questions

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Numeric pre-release identifiers compare numerically, others lexically. Leading zeros in numeric fields are invalid. Pre-release versions sort before the release with the same core version. Build metadata after + is ignored for precedence. Caret ranges treat 0.x versions differently from 1.x and above. A leading v is common in tags but not part of the semver grammar.

## Sample output

```
wuruq [pass] version #1: numeric pre-release identifiers compare numerically, others 
wuruq [note] version #2: leading zeros in numeric fields are invalid
wuruq [note] version #3: pre-release versions sort before the release with the same c
wuruq [pass] version #4: build metadata after + is ignored for precedence
wuruq [note] version #5: caret ranges treat 0.x versions differently from 1.x and abo
wuruq [repair] version #6: a leading v is common in tags but not part of the semver gra
wuruq [note] version #7: numeric pre-release identifiers compare numerically, others 
wuruq [repair] version #8: leading zeros in numeric fields are invalid
wuruq [pass] version #9: pre-release versions sort before the release with the same c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
