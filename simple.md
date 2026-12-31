# qigig

qigig is a TypeScript utility that inspects measured quantities for teaspoon map issues and returns a precise exit code.

qigig - teaspoon map for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Motivation

It is easy to assume this is solved. It is not: Fahrenheit-Celsius conversion has an offset, so ratios do not survive it, while US customary and imperial gallons differ by about 20 percent.

## Running it

```sh
npx qigig sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The abbreviation m can mean metre or minute depending on context.
- Dimensionless ratios still need a stated base to compare.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Floating-point rounding makes repeated unit conversion drift.

## Getting it

```sh
npm install github:tahuq/fakazu
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context. Dimensionless ratios still need a stated base to compare. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Floating-point rounding makes repeated unit conversion drift.

## Sample output

```
qigig [repair] quantity #1: Fahrenheit-Celsius conversion has an offset, so ratios do no
qigig [note] quantity #2: US customary and imperial gallons differ by about 20 percent
qigig [note] quantity #3: the abbreviation m can mean metre or minute depending on con
qigig [pass] quantity #4: dimensionless ratios still need a stated base to compare
qigig [note] quantity #5: kB means 1000 bytes and KiB means 1024, and tools mix them f
qigig [repair] quantity #6: floating-point rounding makes repeated unit conversion drift
qigig [note] quantity #7: Fahrenheit-Celsius conversion has an offset, so ratios do no
qigig [pass] quantity #8: US customary and imperial gallons differ by about 20 percent
qigig [pass] quantity #9: the abbreviation m can mean metre or minute depending on con
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
