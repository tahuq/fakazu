# xicen

xicen is a TypeScript utility that inspects dates and durations for weekend lint issues and returns a precise exit code.

xicen - weekend lint for dates and durations, in TypeScript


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
npx xicen sample.time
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
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## What it catches

- The IANA time zone database changes several times a year.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- Adding a month to January 31 has no single right answer.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Questions

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Malformed timestamps are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Time zone abbreviations like CST are ambiguous across regions. Leap seconds exist in UTC but most systems ignore them. The IANA time zone database changes several times a year. Epoch timestamps can be seconds, milliseconds or microseconds. Adding a month to January 31 has no single right answer. ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Sample output

```
xicen [note] timestamp #1: time zone abbreviations like CST are ambiguous across region
xicen [note] timestamp #2: leap seconds exist in UTC but most systems ignore them
xicen [repair] timestamp #3: the IANA time zone database changes several times a year
xicen [pass] timestamp #4: epoch timestamps can be seconds, milliseconds or microsecond
xicen [pass] timestamp #5: adding a month to January 31 has no single right answer
xicen [repair] timestamp #6: ISO 8601 allows week dates and ordinal dates as well as cale
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

xicen only handles weekend lint for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
