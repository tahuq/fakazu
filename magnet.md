# kicag

kicag is a TypeScript utility that inspects YAML documents for hashcmt stats issues and returns a precise exit code.

kicag - hashcmt stats for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Running it

```sh
npx kicag sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. On top of that, anchors and aliases can expand exponentially (the billion laughs pattern).

## Getting it

```sh
npm install github:tahuq/fakazu
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- A document can hold several streams separated by ---.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- Tabs are not allowed for indentation, only spaces.
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--limit N` | inspect at most N documents |

## Known gaps

Malformed documents are flagged, not repaired.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Anchors and aliases can expand exponentially (the billion laughs pattern). A document can hold several streams separated by ---. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Tabs are not allowed for indentation, only spaces. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Sample output

```
kicag [note] document #1: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
kicag [note] document #2: anchors and aliases can expand exponentially (the billion la
kicag [repair] document #3: a document can hold several streams separated by ---
kicag [pass] document #4: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
kicag [repair] document #5: tabs are not allowed for indentation, only spaces
kicag [note] document #6: the Norway problem: unquoted NO, off and y become booleans u
kicag [note] document #7: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
kicag [pass] document #8: anchors and aliases can expand exponentially (the billion la
kicag [pass] document #9: a document can hold several streams separated by ---
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
