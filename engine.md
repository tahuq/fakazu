# xibef

xibef is a TypeScript utility that inspects version strings for stable audit issues and returns a precise exit code.

xibef - stable audit for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Running it

```sh
npx xibef sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Numeric pre-release identifiers compare numerically, others lexically. On top of that, a leading v is common in tags but not part of the semver grammar.

## Getting it

```sh
npm install github:tahuq/fakazu
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Build metadata after + is ignored for precedence.
- Pre-release versions sort before the release with the same core version.
- Caret ranges treat 0.x versions differently from 1.x and above.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N versions |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed versions are flagged, not repaired.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Numeric pre-release identifiers compare numerically, others lexically. A leading v is common in tags but not part of the semver grammar. Build metadata after + is ignored for precedence. Pre-release versions sort before the release with the same core version. Caret ranges treat 0.x versions differently from 1.x and above. Leading zeros in numeric fields are invalid.

## Sample output

```
xibef [repair] version #1: numeric pre-release identifiers compare numerically, others 
xibef [pass] version #2: a leading v is common in tags but not part of the semver gra
xibef [note] version #3: build metadata after + is ignored for precedence
xibef [pass] version #4: pre-release versions sort before the release with the same c
xibef [note] version #5: caret ranges treat 0.x versions differently from 1.x and abo
xibef [pass] version #6: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

xibef only handles stable audit for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
