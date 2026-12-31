# lenah

lenah is a TypeScript utility that inspects dates and durations for holiday trace issues and returns a precise exit code.

lenah - holiday trace for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Motivation

The short version: leap seconds exist in UTC but most systems ignore them. Also, the IANA time zone database changes several times a year.

## Running it

```sh
npx lenah sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Adding a month to January 31 has no single right answer.
- Time zone abbreviations like CST are ambiguous across regions.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Epoch timestamps can be seconds, milliseconds or microseconds.

## Getting it

```sh
npm install github:tahuq/fakazu
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N timestamps |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

Leap seconds exist in UTC but most systems ignore them. The IANA time zone database changes several times a year. Adding a month to January 31 has no single right answer. Time zone abbreviations like CST are ambiguous across regions. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
lenah [note] timestamp #1: leap seconds exist in UTC but most systems ignore them
lenah [repair] timestamp #2: the IANA time zone database changes several times a year
lenah [repair] timestamp #3: adding a month to January 31 has no single right answer
lenah [repair] timestamp #4: time zone abbreviations like CST are ambiguous across region
lenah [repair] timestamp #5: ISO 8601 allows week dates and ordinal dates as well as cale
lenah [pass] timestamp #6: epoch timestamps can be seconds, milliseconds or microsecond
lenah [pass] timestamp #7: leap seconds exist in UTC but most systems ignore them
lenah [repair] timestamp #8: the IANA time zone database changes several times a year
lenah [repair] timestamp #9: adding a month to January 31 has no single right answer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

lenah only handles holiday trace for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
