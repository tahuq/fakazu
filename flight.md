# kuran

I wrote kuran after the third time smear report in dates and durations broke a release; it is one TypeScript file.

kuran - smear report for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Motivation

Background. Time zone abbreviations like CST are ambiguous across regions. On top of that, leap seconds exist in UTC but most systems ignore them.

## Getting it

```sh
npm install github:tahuq/fakazu
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx kuran sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## What it catches

- The IANA time zone database changes several times a year.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Epoch timestamps can be seconds, milliseconds or microseconds.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Malformed timestamps are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

Time zone abbreviations like CST are ambiguous across regions. Leap seconds exist in UTC but most systems ignore them. The IANA time zone database changes several times a year. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Epoch timestamps can be seconds, milliseconds or microseconds. Adding a month to January 31 has no single right answer.

## Sample output

```
kuran [pass] timestamp #1: time zone abbreviations like CST are ambiguous across region
kuran [pass] timestamp #2: leap seconds exist in UTC but most systems ignore them
kuran [repair] timestamp #3: the IANA time zone database changes several times a year
kuran [note] timestamp #4: ISO 8601 allows week dates and ordinal dates as well as cale
kuran [repair] timestamp #5: epoch timestamps can be seconds, milliseconds or microsecond
kuran [repair] timestamp #6: adding a month to January 31 has no single right answer
kuran [pass] timestamp #7: time zone abbreviations like CST are ambiguous across region
kuran [pass] timestamp #8: leap seconds exist in UTC but most systems ignore them
kuran [pass] timestamp #9: the IANA time zone database changes several times a year
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
