# tawul

tawul is a TypeScript utility that inspects measured quantities for factor diff issues and returns a precise exit code.

tawul - factor diff for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Running it

```sh
npx tawul sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. The abbreviation m can mean metre or minute depending on context. On top of that, US customary and imperial gallons differ by about 20 percent.

## Getting it

```sh
npm install github:tahuq/fakazu
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Floating-point rounding makes repeated unit conversion drift.
- Dimensionless ratios still need a stated base to compare.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--limit N` | inspect at most N quantitys |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

The abbreviation m can mean metre or minute depending on context. US customary and imperial gallons differ by about 20 percent. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Floating-point rounding makes repeated unit conversion drift. Dimensionless ratios still need a stated base to compare. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
tawul [pass] quantity #1: the abbreviation m can mean metre or minute depending on con
tawul [pass] quantity #2: US customary and imperial gallons differ by about 20 percent
tawul [pass] quantity #3: kB means 1000 bytes and KiB means 1024, and tools mix them f
tawul [pass] quantity #4: floating-point rounding makes repeated unit conversion drift
tawul [pass] quantity #5: dimensionless ratios still need a stated base to compare
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

tawul only handles factor diff for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
