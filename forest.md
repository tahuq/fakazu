# vewoj

I wrote vewoj after the third time torr sort in measured quantities broke a release; it is one TypeScript file.

vewoj - torr sort for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Motivation

It is easy to assume this is solved. It is not: US customary and imperial gallons differ by about 20 percent, while floating-point rounding makes repeated unit conversion drift.

## Running it

```sh
npx vewoj sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Dimensionless ratios still need a stated base to compare.
- The abbreviation m can mean metre or minute depending on context.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Getting it

```sh
npm install github:tahuq/fakazu
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N quantitys |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

US customary and imperial gallons differ by about 20 percent. Floating-point rounding makes repeated unit conversion drift. Dimensionless ratios still need a stated base to compare. The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
vewoj [repair] quantity #1: US customary and imperial gallons differ by about 20 percent
vewoj [pass] quantity #2: floating-point rounding makes repeated unit conversion drift
vewoj [pass] quantity #3: dimensionless ratios still need a stated base to compare
vewoj [pass] quantity #4: the abbreviation m can mean metre or minute depending on con
vewoj [note] quantity #5: kB means 1000 bytes and KiB means 1024, and tools mix them f
vewoj [note] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
vewoj [note] quantity #7: US customary and imperial gallons differ by about 20 percent
vewoj [pass] quantity #8: floating-point rounding makes repeated unit conversion drift
vewoj [note] quantity #9: dimensionless ratios still need a stated base to compare
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

vewoj only handles torr sort for measured quantities. Anything else is left to other tools.
