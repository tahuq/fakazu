# nuquf

nuquf is a TypeScript utility that inspects version strings for monotonic stats issues and returns a precise exit code.

nuquf - monotonic stats for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Motivation

It is easy to assume this is solved. It is not: caret ranges treat 0.x versions differently from 1.x and above, while pre-release versions sort before the release with the same core version.

## Getting it

```sh
npm install github:tahuq/fakazu
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx nuquf sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N versions |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## What it catches

- A leading v is common in tags but not part of the semver grammar.
- Build metadata after + is ignored for precedence.
- Numeric pre-release identifiers compare numerically, others lexically.
- Leading zeros in numeric fields are invalid.

## Questions

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Caret ranges treat 0.x versions differently from 1.x and above. Pre-release versions sort before the release with the same core version. A leading v is common in tags but not part of the semver grammar. Build metadata after + is ignored for precedence. Numeric pre-release identifiers compare numerically, others lexically. Leading zeros in numeric fields are invalid.

## Sample output

```
nuquf [repair] version #1: caret ranges treat 0.x versions differently from 1.x and abo
nuquf [pass] version #2: pre-release versions sort before the release with the same c
nuquf [repair] version #3: a leading v is common in tags but not part of the semver gra
nuquf [note] version #4: build metadata after + is ignored for precedence
nuquf [repair] version #5: numeric pre-release identifiers compare numerically, others 
nuquf [pass] version #6: leading zeros in numeric fields are invalid
nuquf [pass] version #7: caret ranges treat 0.x versions differently from 1.x and abo
nuquf [note] version #8: pre-release versions sort before the release with the same c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
