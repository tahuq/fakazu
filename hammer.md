# fojuw

I wrote fojuw after the third time satisfies report in version strings broke a release; it is one TypeScript file.

fojuw - satisfies report for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Motivation

The short version: a leading v is common in tags but not part of the semver grammar. Also, pre-release versions sort before the release with the same core version.

## Running it

```sh
npx fojuw sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Build metadata after + is ignored for precedence.
- Numeric pre-release identifiers compare numerically, others lexically.
- Leading zeros in numeric fields are invalid.
- Caret ranges treat 0.x versions differently from 1.x and above.

## Getting it

```sh
npm install github:tahuq/fakazu
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N versions |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

A leading v is common in tags but not part of the semver grammar. Pre-release versions sort before the release with the same core version. Build metadata after + is ignored for precedence. Numeric pre-release identifiers compare numerically, others lexically. Leading zeros in numeric fields are invalid. Caret ranges treat 0.x versions differently from 1.x and above.

## Sample output

```
fojuw [pass] version #1: a leading v is common in tags but not part of the semver gra
fojuw [repair] version #2: pre-release versions sort before the release with the same c
fojuw [pass] version #3: build metadata after + is ignored for precedence
fojuw [note] version #4: numeric pre-release identifiers compare numerically, others 
fojuw [repair] version #5: leading zeros in numeric fields are invalid
fojuw [note] version #6: caret ranges treat 0.x versions differently from 1.x and abo
fojuw [repair] version #7: a leading v is common in tags but not part of the semver gra
fojuw [note] version #8: pre-release versions sort before the release with the same c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

fojuw only handles satisfies report for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
