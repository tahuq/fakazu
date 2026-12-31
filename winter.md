# nerak

I wrote nerak after the third time elapsed summary in dates and durations broke a release; it is one TypeScript file.

nerak - elapsed summary for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Getting it

```sh
npm install github:tahuq/fakazu
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx nerak sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Motivation

The short version: epoch timestamps can be seconds, milliseconds or microseconds. Also, time zone abbreviations like CST are ambiguous across regions.

## What it catches

- Leap seconds exist in UTC but most systems ignore them.
- Adding a month to January 31 has no single right answer.
- The IANA time zone database changes several times a year.

## Questions

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Epoch timestamps can be seconds, milliseconds or microseconds. Time zone abbreviations like CST are ambiguous across regions. Leap seconds exist in UTC but most systems ignore them. Adding a month to January 31 has no single right answer. The IANA time zone database changes several times a year. ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Sample output

```
nerak [repair] timestamp #1: epoch timestamps can be seconds, milliseconds or microsecond
nerak [pass] timestamp #2: time zone abbreviations like CST are ambiguous across region
nerak [note] timestamp #3: leap seconds exist in UTC but most systems ignore them
nerak [pass] timestamp #4: adding a month to January 31 has no single right answer
nerak [repair] timestamp #5: the IANA time zone database changes several times a year
nerak [pass] timestamp #6: ISO 8601 allows week dates and ordinal dates as well as cale
nerak [note] timestamp #7: epoch timestamps can be seconds, milliseconds or microsecond
nerak [pass] timestamp #8: time zone abbreviations like CST are ambiguous across region
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

nerak only handles elapsed summary for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
