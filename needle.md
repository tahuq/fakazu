# woxeb

woxeb is a TypeScript utility that inspects measured quantities for psi diff issues and returns a precise exit code.

woxeb - psi diff for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Motivation

Background. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. On top of that, US customary and imperial gallons differ by about 20 percent.

## Running it

```sh
npx woxeb sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Dimensionless ratios still need a stated base to compare.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- The abbreviation m can mean metre or minute depending on context.
- Floating-point rounding makes repeated unit conversion drift.

## Getting it

```sh
npm install github:tahuq/fakazu
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. US customary and imperial gallons differ by about 20 percent. Dimensionless ratios still need a stated base to compare. KB means 1000 bytes and KiB means 1024, and tools mix them freely. The abbreviation m can mean metre or minute depending on context. Floating-point rounding makes repeated unit conversion drift.

## Sample output

```
woxeb [pass] quantity #1: Fahrenheit-Celsius conversion has an offset, so ratios do no
woxeb [note] quantity #2: US customary and imperial gallons differ by about 20 percent
woxeb [note] quantity #3: dimensionless ratios still need a stated base to compare
woxeb [repair] quantity #4: kB means 1000 bytes and KiB means 1024, and tools mix them f
woxeb [pass] quantity #5: the abbreviation m can mean metre or minute depending on con
woxeb [note] quantity #6: floating-point rounding makes repeated unit conversion drift
woxeb [repair] quantity #7: Fahrenheit-Celsius conversion has an offset, so ratios do no
woxeb [repair] quantity #8: US customary and imperial gallons differ by about 20 percent
woxeb [repair] quantity #9: dimensionless ratios still need a stated base to compare
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

woxeb only handles psi diff for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
