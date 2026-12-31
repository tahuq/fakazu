# qobul

I wrote qobul after the third time fathom map in measured quantities broke a release; it is one TypeScript file.

qobul - fathom map for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Getting it

```sh
npm install github:tahuq/fakazu
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx qobul sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. KB means 1000 bytes and KiB means 1024, and tools mix them freely. On top of that, US customary and imperial gallons differ by about 20 percent.

## What it catches

- Dimensionless ratios still need a stated base to compare.
- Floating-point rounding makes repeated unit conversion drift.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- The abbreviation m can mean metre or minute depending on context.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent. Dimensionless ratios still need a stated base to compare. Floating-point rounding makes repeated unit conversion drift. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context.

## Sample output

```
qobul [repair] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
qobul [pass] quantity #2: US customary and imperial gallons differ by about 20 percent
qobul [note] quantity #3: dimensionless ratios still need a stated base to compare
qobul [note] quantity #4: floating-point rounding makes repeated unit conversion drift
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

qobul only handles fathom map for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
