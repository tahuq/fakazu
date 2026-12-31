# cukej

cukej is a TypeScript utility that inspects dates and durations for cutoff sort issues and returns a precise exit code.

cukej - cutoff sort for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Motivation

The short version: adding a month to January 31 has no single right answer. Also, ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Running it

```sh
npx cukej sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Epoch timestamps can be seconds, milliseconds or microseconds.
- The IANA time zone database changes several times a year.
- Leap seconds exist in UTC but most systems ignore them.
- Time zone abbreviations like CST are ambiguous across regions.

## Getting it

```sh
npm install github:tahuq/fakazu
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N timestamps |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

Adding a month to January 31 has no single right answer. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Epoch timestamps can be seconds, milliseconds or microseconds. The IANA time zone database changes several times a year. Leap seconds exist in UTC but most systems ignore them. Time zone abbreviations like CST are ambiguous across regions.

## Sample output

```
cukej [pass] timestamp #1: adding a month to January 31 has no single right answer
cukej [pass] timestamp #2: ISO 8601 allows week dates and ordinal dates as well as cale
cukej [pass] timestamp #3: epoch timestamps can be seconds, milliseconds or microsecond
cukej [note] timestamp #4: the IANA time zone database changes several times a year
cukej [note] timestamp #5: leap seconds exist in UTC but most systems ignore them
cukej [pass] timestamp #6: time zone abbreviations like CST are ambiguous across region
cukej [note] timestamp #7: adding a month to January 31 has no single right answer
cukej [pass] timestamp #8: ISO 8601 allows week dates and ordinal dates as well as cale
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

cukej only handles cutoff sort for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
