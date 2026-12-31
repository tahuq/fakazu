# quved

I wrote quved after the third time folded guard in YAML documents broke a release; it is one TypeScript file.

quved - folded guard for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Running it

```sh
npx quved sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: a document can hold several streams separated by ---, while the Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Getting it

```sh
npm install github:tahuq/fakazu
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Anchors and aliases can expand exponentially (the billion laughs pattern).
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N documents |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed documents are flagged, not repaired.

## Questions

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

A document can hold several streams separated by ---. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Anchors and aliases can expand exponentially (the billion laughs pattern). Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Tabs are not allowed for indentation, only spaces.

## Sample output

```
quved [note] document #1: a document can hold several streams separated by ---
quved [note] document #2: the Norway problem: unquoted NO, off and y become booleans u
quved [note] document #3: anchors and aliases can expand exponentially (the billion la
quved [note] document #4: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
quved [pass] document #5: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

quved only handles folded guard for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
