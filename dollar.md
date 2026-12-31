# doxeh

doxeh is a TypeScript utility that inspects version strings for lts summary issues and returns a precise exit code.

doxeh - lts summary for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Motivation

It is easy to assume this is solved. It is not: build metadata after + is ignored for precedence, while numeric pre-release identifiers compare numerically, others lexically.

## Getting it

```sh
npm install github:tahuq/fakazu
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx doxeh sample.semver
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
| `--limit N` | inspect at most N versions |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## What it catches

- Caret ranges treat 0.x versions differently from 1.x and above.
- Pre-release versions sort before the release with the same core version.
- Leading zeros in numeric fields are invalid.
- A leading v is common in tags but not part of the semver grammar.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Build metadata after + is ignored for precedence. Numeric pre-release identifiers compare numerically, others lexically. Caret ranges treat 0.x versions differently from 1.x and above. Pre-release versions sort before the release with the same core version. Leading zeros in numeric fields are invalid. A leading v is common in tags but not part of the semver grammar.

## Sample output

```
doxeh [note] version #1: build metadata after + is ignored for precedence
doxeh [repair] version #2: numeric pre-release identifiers compare numerically, others 
doxeh [note] version #3: caret ranges treat 0.x versions differently from 1.x and abo
doxeh [note] version #4: pre-release versions sort before the release with the same c
doxeh [pass] version #5: leading zeros in numeric fields are invalid
doxeh [repair] version #6: a leading v is common in tags but not part of the semver gra
doxeh [repair] version #7: build metadata after + is ignored for precedence
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
