# jupon

I wrote jupon after the third time workday fix in dates and durations broke a release; it is one TypeScript file.

jupon - workday fix for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Getting it

```sh
npm install github:tahuq/fakazu
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx jupon sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N timestamps |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Motivation

The short version: ISO 8601 allows week dates and ordinal dates as well as calendar dates. Also, leap seconds exist in UTC but most systems ignore them.

## What it catches

- Adding a month to January 31 has no single right answer.
- Time zone abbreviations like CST are ambiguous across regions.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- The IANA time zone database changes several times a year.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

ISO 8601 allows week dates and ordinal dates as well as calendar dates. Leap seconds exist in UTC but most systems ignore them. Adding a month to January 31 has no single right answer. Time zone abbreviations like CST are ambiguous across regions. Epoch timestamps can be seconds, milliseconds or microseconds. The IANA time zone database changes several times a year.

## Sample output

```
jupon [pass] timestamp #1: ISO 8601 allows week dates and ordinal dates as well as cale
jupon [repair] timestamp #2: leap seconds exist in UTC but most systems ignore them
jupon [repair] timestamp #3: adding a month to January 31 has no single right answer
jupon [note] timestamp #4: time zone abbreviations like CST are ambiguous across region
jupon [repair] timestamp #5: epoch timestamps can be seconds, milliseconds or microsecond
jupon [note] timestamp #6: the IANA time zone database changes several times a year
jupon [pass] timestamp #7: ISO 8601 allows week dates and ordinal dates as well as cale
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
