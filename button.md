# pafiv

pafiv is a TypeScript utility that inspects measured quantities for litre lint issues and returns a precise exit code.

pafiv - litre lint for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Getting it

```sh
npm install github:tahuq/fakazu
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx pafiv sample.units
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
| `--limit N` | inspect at most N quantitys |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Motivation

Background. Floating-point rounding makes repeated unit conversion drift. On top of that, Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## What it catches

- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- US customary and imperial gallons differ by about 20 percent.
- The abbreviation m can mean metre or minute depending on context.
- Dimensionless ratios still need a stated base to compare.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

Floating-point rounding makes repeated unit conversion drift. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context. Dimensionless ratios still need a stated base to compare.

## Sample output

```
pafiv [note] quantity #1: floating-point rounding makes repeated unit conversion drift
pafiv [repair] quantity #2: Fahrenheit-Celsius conversion has an offset, so ratios do no
pafiv [repair] quantity #3: kB means 1000 bytes and KiB means 1024, and tools mix them f
pafiv [note] quantity #4: US customary and imperial gallons differ by about 20 percent
pafiv [note] quantity #5: the abbreviation m can mean metre or minute depending on con
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

pafiv only handles litre lint for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
