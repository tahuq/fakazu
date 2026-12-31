# wodov

I wrote wodov after the third time pipe trace in YAML documents broke a release; it is one TypeScript file.

wodov - pipe trace for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Motivation

It is easy to assume this is solved. It is not: YAML 1.1 and 1.2 disagree on octal literals and boolean spellings, while merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Getting it

```sh
npm install github:tahuq/fakazu
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx wodov sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N documents |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## What it catches

- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- Tabs are not allowed for indentation, only spaces.
- A document can hold several streams separated by ---.

## Questions

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Malformed documents are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Tabs are not allowed for indentation, only spaces. A document can hold several streams separated by ---. Anchors and aliases can expand exponentially (the billion laughs pattern).

## Sample output

```
wodov [pass] document #1: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
wodov [pass] document #2: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
wodov [note] document #3: the Norway problem: unquoted NO, off and y become booleans u
wodov [repair] document #4: tabs are not allowed for indentation, only spaces
wodov [repair] document #5: a document can hold several streams separated by ---
wodov [note] document #6: anchors and aliases can expand exponentially (the billion la
wodov [pass] document #7: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

wodov only handles pipe trace for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
