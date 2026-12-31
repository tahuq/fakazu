# xiteq

I wrote xiteq after the third time sorted guard in YAML documents broke a release; it is one TypeScript file.

xiteq - sorted guard for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Motivation

The short version: the Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Also, anchors and aliases can expand exponentially (the billion laughs pattern).

## Running it

```sh
npx xiteq sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- A document can hold several streams separated by ---.

## Getting it

```sh
npm install github:tahuq/fakazu
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N documents |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Anchors and aliases can expand exponentially (the billion laughs pattern). YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. A document can hold several streams separated by ---. Tabs are not allowed for indentation, only spaces.

## Sample output

```
xiteq [repair] document #1: the Norway problem: unquoted NO, off and y become booleans u
xiteq [note] document #2: anchors and aliases can expand exponentially (the billion la
xiteq [pass] document #3: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
xiteq [repair] document #4: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
xiteq [repair] document #5: a document can hold several streams separated by ---
xiteq [pass] document #6: tabs are not allowed for indentation, only spaces
xiteq [pass] document #7: the Norway problem: unquoted NO, off and y become booleans u
xiteq [note] document #8: anchors and aliases can expand exponentially (the billion la
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

xiteq only handles sorted guard for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
