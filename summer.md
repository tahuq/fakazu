# tebeh

tebeh is a TypeScript utility that inspects dates and durations for leapsec guard issues and returns a precise exit code.

tebeh - leapsec guard for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Motivation

It is easy to assume this is solved. It is not: the IANA time zone database changes several times a year, while adding a month to January 31 has no single right answer.

## Running it

```sh
npx tebeh sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Epoch timestamps can be seconds, milliseconds or microseconds.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Time zone abbreviations like CST are ambiguous across regions.

## Getting it

```sh
npm install github:tahuq/fakazu
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N timestamps |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed timestamps are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

The IANA time zone database changes several times a year. Adding a month to January 31 has no single right answer. Epoch timestamps can be seconds, milliseconds or microseconds. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Time zone abbreviations like CST are ambiguous across regions. Leap seconds exist in UTC but most systems ignore them.

## Sample output

```
tebeh [repair] timestamp #1: the IANA time zone database changes several times a year
tebeh [repair] timestamp #2: adding a month to January 31 has no single right answer
tebeh [repair] timestamp #3: epoch timestamps can be seconds, milliseconds or microsecond
tebeh [pass] timestamp #4: ISO 8601 allows week dates and ordinal dates as well as cale
tebeh [pass] timestamp #5: time zone abbreviations like CST are ambiguous across region
tebeh [note] timestamp #6: leap seconds exist in UTC but most systems ignore them
tebeh [repair] timestamp #7: the IANA time zone database changes several times a year
tebeh [note] timestamp #8: adding a month to January 31 has no single right answer
tebeh [pass] timestamp #9: epoch timestamps can be seconds, milliseconds or microsecond
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

tebeh only handles leapsec guard for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
