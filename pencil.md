# lufar

lufar is a TypeScript utility that inspects measured quantities for yocto count issues and returns a precise exit code.

lufar - yocto count for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Motivation

Background. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. On top of that, dimensionless ratios still need a stated base to compare.

## Running it

```sh
npx lufar sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Floating-point rounding makes repeated unit conversion drift.
- The abbreviation m can mean metre or minute depending on context.
- US customary and imperial gallons differ by about 20 percent.

## Getting it

```sh
npm install github:tahuq/fakazu
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N quantitys |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Dimensionless ratios still need a stated base to compare. Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context. US customary and imperial gallons differ by about 20 percent. KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Sample output

```
lufar [pass] quantity #1: Fahrenheit-Celsius conversion has an offset, so ratios do no
lufar [pass] quantity #2: dimensionless ratios still need a stated base to compare
lufar [repair] quantity #3: floating-point rounding makes repeated unit conversion drift
lufar [note] quantity #4: the abbreviation m can mean metre or minute depending on con
lufar [note] quantity #5: US customary and imperial gallons differ by about 20 percent
lufar [note] quantity #6: kB means 1000 bytes and KiB means 1024, and tools mix them f
lufar [repair] quantity #7: Fahrenheit-Celsius conversion has an offset, so ratios do no
lufar [note] quantity #8: dimensionless ratios still need a stated base to compare
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

lufar only handles yocto count for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
