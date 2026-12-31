# daxas

daxas is a TypeScript utility that inspects version strings for preview score issues and returns a precise exit code.

daxas - preview score for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Motivation

The short version: caret ranges treat 0.x versions differently from 1.x and above. Also, leading zeros in numeric fields are invalid.

## Getting it

```sh
npm install github:tahuq/fakazu
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx daxas sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N versions |
| `-` | read from stdin |

## What it catches

- Pre-release versions sort before the release with the same core version.
- A leading v is common in tags but not part of the semver grammar.
- Build metadata after + is ignored for precedence.
- Numeric pre-release identifiers compare numerically, others lexically.

## Questions

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Caret ranges treat 0.x versions differently from 1.x and above. Leading zeros in numeric fields are invalid. Pre-release versions sort before the release with the same core version. A leading v is common in tags but not part of the semver grammar. Build metadata after + is ignored for precedence. Numeric pre-release identifiers compare numerically, others lexically.

## Sample output

```
daxas [pass] version #1: caret ranges treat 0.x versions differently from 1.x and abo
daxas [pass] version #2: leading zeros in numeric fields are invalid
daxas [repair] version #3: pre-release versions sort before the release with the same c
daxas [repair] version #4: a leading v is common in tags but not part of the semver gra
daxas [pass] version #5: build metadata after + is ignored for precedence
daxas [repair] version #6: numeric pre-release identifiers compare numerically, others 
daxas [pass] version #7: caret ranges treat 0.x versions differently from 1.x and abo
daxas [repair] version #8: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
