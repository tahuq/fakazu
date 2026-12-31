# coqur

coqur is a TypeScript utility that inspects version strings for skip watch issues and returns a precise exit code.

coqur - skip watch for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Motivation

Background. Build metadata after + is ignored for precedence. On top of that, numeric pre-release identifiers compare numerically, others lexically.

## Running it

```sh
npx coqur sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A leading v is common in tags but not part of the semver grammar.
- Leading zeros in numeric fields are invalid.
- Pre-release versions sort before the release with the same core version.

## Getting it

```sh
npm install github:tahuq/fakazu
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Build metadata after + is ignored for precedence. Numeric pre-release identifiers compare numerically, others lexically. A leading v is common in tags but not part of the semver grammar. Leading zeros in numeric fields are invalid. Pre-release versions sort before the release with the same core version. Caret ranges treat 0.x versions differently from 1.x and above.

## Sample output

```
coqur [repair] version #1: build metadata after + is ignored for precedence
coqur [note] version #2: numeric pre-release identifiers compare numerically, others 
coqur [note] version #3: a leading v is common in tags but not part of the semver gra
coqur [repair] version #4: leading zeros in numeric fields are invalid
coqur [repair] version #5: pre-release versions sort before the release with the same c
coqur [note] version #6: caret ranges treat 0.x versions differently from 1.x and abo
coqur [repair] version #7: build metadata after + is ignored for precedence
coqur [pass] version #8: numeric pre-release identifiers compare numerically, others 
coqur [note] version #9: a leading v is common in tags but not part of the semver gra
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

coqur only handles skip watch for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
